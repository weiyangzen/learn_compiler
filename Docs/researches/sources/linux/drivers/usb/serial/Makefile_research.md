# Research: sources/linux/drivers/usb/serial/Makefile

## Purpose
This Makefile maps USB serial Kconfig symbols to core and device-specific objects. It is the build manifest for `drivers/usb/serial`.

## Important APIs/Data Structures
- `obj-$(CONFIG_USB_SERIAL) += usbserial.o` builds the shared USB serial core.
- `usbserial-y := usb-serial.o generic.o bus.o` defines the base core object list.
- `usbserial-$(CONFIG_USB_SERIAL_CONSOLE) += console.o` folds console support into the core only when configured.
- `obj-$(CONFIG_USB_SERIAL_*) += *.o` lines map individual adapters to modules.

## Control Flow
Kbuild includes the core when `USB_SERIAL` is enabled and appends optional core pieces and adapter modules based on specific symbols. Device drivers are mostly one source file per module, for example `cp210x.o`, `ch341.o`, and `cypress_m8.o`.

## Dependencies
The Makefile depends on `drivers/usb/serial/Kconfig` for symbol definitions and on the USB serial core APIs used by the individual C files.

## Integration Points
The resulting modules register `struct usb_serial_driver` instances with the USB serial core and bus code. The Makefile also ensures `bus.o` is part of the core, which is required for per-port device registration.

## Risks
Incorrect symbol/object mapping would silently omit a driver or build the wrong module name. Console support is linked into `usbserial.o`, so it cannot be loaded independently.

## Test/Build Signals
Build tests should enable representative symbols and confirm the expected objects: `usbserial.o` for the core, `aircable.o`, `ark3116.o`, `belkin_sa.o`, `ch341.o`, `cp210x.o`, `cyberjack.o`, and `cypress_m8.o` for this work-item subset.
