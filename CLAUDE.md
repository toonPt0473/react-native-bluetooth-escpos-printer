# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

React Native plugin for Bluetooth ESC/POS & TSC printers. Supports both Android and iOS platforms for connecting to Bluetooth thermal printers and printing receipts, labels, barcodes, and QR codes.

## Architecture

### Platform-Specific Implementations

**Android** (`android/src/main/java/cn/jystudio/bluetooth/`)
- `BluetoothService.java`: Core Bluetooth connection management with observer pattern
  - Manages connection states: STATE_NONE, STATE_CONNECTING, STATE_CONNECTED
  - Uses ConnectedThread for socket communication
  - UUID: `00001101-0000-1000-8000-00805F9B34FB` (standard SPP UUID)
- `RNBluetoothManagerModule.java`: Bridge for React Native Bluetooth operations
- `escpos/RNBluetoothEscposPrinterModule.java`: ESC/POS printer commands (receipts)
- `tsc/RNBluetoothTscPrinterModule.java`: TSC printer commands (labels)
- `RNBluetoothEscposPrinterPackage.java`: Registers all three native modules

**iOS** (`ios/`)
- `RNBluetoothManager.{h,m}`: Core Bluetooth Central Manager implementation
  - Uses CoreBluetooth framework (CBCentralManagerDelegate, CBPeripheralDelegate)
  - WriteDataToBleDelegate protocol for async write operations
- `RNBluetoothEscposPrinter.{h,m}`: ESC/POS printer implementation
- `RNBluetoothTscPrinter.{h,m}`: TSC/ZPL label printer implementation
- `ImageUtils.{h,m}`: Image processing utilities for printing
- `ColumnSplitedString.{h,m}`: Text column layout helpers
- `ZXingObjC-3.2.2/`: QR code and barcode generation library

### JavaScript Layer

**index.js**: Main entry point exporting three modules
- `BluetoothManager`: Device scanning, connection, pairing
- `BluetoothEscposPrinter`: Receipt printing (ESC/POS commands)
- `BluetoothTscPrinter`: Label printing (TSC commands)

All constants (ALIGN, FONTTYPE, BARCODETYPE, ROTATION, etc.) are defined here.

## Key Concepts

### Printer Types

1. **ESC/POS Printer** (Receipt printing)
   - Used for thermal receipt printers (58mm, 80mm)
   - Commands: printText(), printColumn(), printPic(), printPicZPL(), printQRCode(), printBarCode()
   - Supports text formatting, alignment, column layouts
   - **printPicZPL()**: New method for printing images to Zebra printers using ZPL commands (Android only)

2. **TSC Printer** (Label printing)
   - Used for label printers (ZPL-compatible)
   - Single method: printLabel() with comprehensive options object
   - Supports text, barcodes, QR codes, images on labels

### Connection Flow

1. Check Bluetooth enabled: `BluetoothManager.isBluetoothEnabled()`
2. Scan devices: `BluetoothManager.scanDevices()`
   - Listen to events: EVENT_DEVICE_ALREADY_PAIRED, EVENT_DEVICE_FOUND
3. Connect: `BluetoothManager.connect(deviceAddress)`
4. Print operations via BluetoothEscposPrinter or BluetoothTscPrinter
5. Disconnect: `BluetoothManager.unpair(deviceAddress)`

### Android vs iOS Differences

- `enableBluetooth()` / `disableBluetooth()`: Android only (iOS resolves with nil)
- Android uses reflection to create RfcommSocket (tries ports 1-3, then UUID)
- iOS uses CoreBluetooth with service/characteristic discovery
- Encoding differences: Android defaults to GBK, iOS uses different approach

## Development Commands

This is a React Native library package - no build commands defined. Development typically done in:
- Example app: `examples/` directory
- Integration: Link to a React Native project via `react-native link` or auto-linking

## Build Configuration

**Android**
- `compileSdkVersion`: 30
- `minSdkVersion`: 16
- `targetSdkVersion`: 24
- Dependencies: react-native, support-v4:27.0.0, zxing:core:3.3.0

**iOS**
- Uses CocoaPods (see .podspec)
- ZXingObjC bundled for barcode/QR code generation

## Current Branch Context

Main branch: `master`
Current branch: `zpl` (likely for ZPL printer support development)

## Common Patterns

**Printing a receipt (ESC/POS)**:
```javascript
await BluetoothEscposPrinter.printerAlign(BluetoothEscposPrinter.ALIGN.CENTER);
await BluetoothEscposPrinter.printText("Header Text\n\r", {encoding:'GBK', widthtimes:3, heigthtimes:3});
await BluetoothEscposPrinter.printColumn([12,6,6,8], [ALIGN.LEFT, ALIGN.CENTER, ALIGN.CENTER, ALIGN.RIGHT], ["Item","Qty","Price","Total"], {});
```

**Printing a label (TSC)**:
```javascript
await BluetoothTscPrinter.printLabel({
  width: 40, height: 30, gap: 20,
  direction: BluetoothTscPrinter.DIRECTION.FORWARD,
  text: [{text: 'Label Text', x: 20, y: 0, fonttype: FONTTYPE.SIMPLIFIED_CHINESE, rotation: ROTATION.ROTATION_0}],
  qrcode: [{x: 20, y: 96, level: EEC.LEVEL_L, width: 3, code: 'QR content'}],
  barcode: [{x: 120, y: 96, type: BARCODETYPE.CODE128, height: 40, code: '1234567890'}]
});
```

**Printing an image to Zebra printer (ZPL - Android only)**:
```javascript
// base64Image should be without schema prefix (no "data:image/png;base64,")
await BluetoothEscposPrinter.printPicZPL(base64Image, {
  width: 550,         // resize image to 550 dots width (for 2.84" @ 203 DPI)
  x: 0,               // X position on label (default: 0)
  y: 0,               // Y position on label (default: 0)
  threshold: 128,     // Black/white threshold 0-255 (default: 128)
  topPadding: 10,     // Top margin in dots (default: 0)
  bottomPadding: 10   // Bottom margin in dots (default: 0)
});

// Simple usage (only specify width, label length auto-calculated)
await BluetoothEscposPrinter.printPicZPL(base64Image, {
  width: 550
});
```

## Important Notes

- All print operations are async (return Promises)
- Device scanning emits events via DeviceEventEmitter
- Image printing requires base64-encoded images (without schema prefix)
- Text encoding critical for Chinese/Korean characters
- Column widths calculated by character length (ASCII=1, Chinese=2)
- **printPicZPL()**:
  - Android only (not implemented for iOS)
  - Automatically converts images to monochrome (black & white)
  - Uses ZPL ^GFA command for graphic printing
  - Designed for Zebra thermal printers
  - **Label length auto-calculated** from image height + padding (uses ^LL command)
  - Image quality depends on monochrome conversion threshold (default: 128, adjustable 0-255)
  - Recommended width for 2.84" printer @ 203 DPI: 550-560 dots
  - Recommended width for 2.84" printer @ 300 DPI: 820-840 dots
