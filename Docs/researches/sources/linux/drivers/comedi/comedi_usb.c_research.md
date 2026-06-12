# Research: sources/linux/drivers/comedi/comedi_usb.c

## Purpose
This file provides the USB bus adaptor layer for Comedi. It offers small wrappers that let a low-level USB Comedi driver map back from `struct comedi_device` to `usb_interface` or `usb_device`, auto-configure a Comedi device from USB probe, and register/unregister the paired Comedi and USB drivers together.

## Important APIs/Data Structures
- `comedi_to_usb_interface()` and `comedi_to_usb_dev()`: recover USB bus objects from `dev->hw_dev`.
- `comedi_usb_auto_config()` / `comedi_usb_auto_unconfig()`: bridge USB probe/disconnect to Comedi core attach/detach.
- `comedi_usb_driver_register()` / `comedi_usb_driver_unregister()`: register both the `comedi_driver` and `usb_driver` with ordered rollback.
- `struct usb_interface`, `struct usb_device`, `struct comedi_device`, `struct comedi_driver`, `struct usb_driver`.

## Control Flow
A low-level USB driver’s probe callback typically calls `comedi_usb_auto_config()`, which forwards the embedded `struct device` plus a driver-defined context into `comedi_auto_config()`. The low-level `auto_attach` path can recover the interface with `comedi_to_usb_interface()` or the parent device with `comedi_to_usb_dev()`. Disconnect calls `comedi_usb_auto_unconfig()`, which returns teardown ownership to the Comedi core. Module init/exit paths can use `comedi_usb_driver_register()` and `comedi_usb_driver_unregister()` so the Comedi driver list and USB core stay in sync.

## Dependencies
- Linux USB core APIs: `usb_register()`, `usb_deregister()`, `to_usb_interface()`, `interface_to_usbdev()`.
- Comedi core APIs: `comedi_auto_config()`, `comedi_auto_unconfig()`, `comedi_driver_register()`, `comedi_driver_unregister()`.

## Integration Points
This helper is the USB equivalent of the PCMCIA helper layer and is meant to be called by low-level USB Comedi modules and their `module_comedi_usb_driver()` macro wrappers. It exports the symbols that bus-facing drivers use to enter the generic Comedi lifecycle without duplicating boilerplate.

## Risks
- The cast helpers rely on `dev->hw_dev` having been populated by a USB-backed auto-configured Comedi device; using them on a non-USB device would be invalid.
- Registration order matters: the helper intentionally registers the Comedi driver before the USB driver and rolls back on USB registration failure.
- The helper does not enforce any USB endpoint or interface validation; that remains the responsibility of the low-level driver.

## Test/Build Signals
- Minimal helper module with exported symbols and module metadata.
- Build success depends on USB and Comedi headers/interfaces being available.
- Runtime sanity signals are successful USB probe to `comedi_auto_config()` handoff and clean rollback if USB registration fails.
