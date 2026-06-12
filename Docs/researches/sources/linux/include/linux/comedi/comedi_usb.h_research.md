# Research: sources/linux/include/linux/comedi/comedi_usb.h

## Purpose
This header declares USB bus integration helpers for COMEDI drivers.

## Important APIs/Data Structures
Public APIs include `comedi_to_usb_interface()`, `comedi_to_usb_dev()`, `comedi_usb_auto_config()`, `comedi_usb_auto_unconfig()`, COMEDI/USB driver register-unregister helpers, and `module_comedi_usb_driver()`.

## Control Flow
USB probe code calls auto-config with a `usb_interface`, COMEDI driver, and context. Disconnect calls auto-unconfig. Conversion helpers recover USB interface or device pointers from a COMEDI device.

## Dependencies
It depends on USB interface/device/driver types, COMEDI core structures, and module-driver registration.

## Integration Points
It bridges USB device lifecycle with COMEDI device creation, low-level attach, and driver module registration.

## Risks
USB disconnect can race with open COMEDI file operations unless core refcounting and detach locks are used correctly. Conversion helpers require a valid hardware-device association.

## Test/Build Signals
Build signals include USB and COMEDI dependencies. Runtime signals include successful COMEDI device creation during USB probe and clean removal during disconnect.
