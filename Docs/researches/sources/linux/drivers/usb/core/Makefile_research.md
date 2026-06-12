# Research: sources/linux/drivers/usb/core/Makefile

## Purpose
This Makefile defines the `usbcore` link unit and optional USB core companion objects.

## Important APIs and Data Structures
The primary Kbuild variable is `usbcore-y`, which includes core objects such as `usb.o`, `hub.o`, `hcd.o`, `urb.o`, `message.o`, `driver.o`, `config.o`, `file.o`, `buffer.o`, `sysfs.o`, `endpoint.o`, `devio.o`, `notify.o`, `generic.o`, `quirks.o`, `devices.o`, `phy.o`, `port.o`, and `trace.o`. Optional additions include `of.o`, `offload.o`, `hcd-pci.o`, `usb-acpi.o`, and onboard-device platform data. `obj-$(CONFIG_USB) += usbcore.o` emits the module or built-in object.

## Control Flow
Kbuild appends mandatory USB core files whenever USB is enabled, then appends optional files according to OF, xHCI sideband, PCI, ACPI, and onboard-device configuration. It also adds an include path for `trace.o` and builds `ledtrig-usbport.o` separately for the USB port LED trigger option.

## Dependencies
The rules depend on `CONFIG_USB`, `CONFIG_OF`, `CONFIG_USB_XHCI_SIDEBAND`, `CONFIG_USB_PCI`, `CONFIG_ACPI`, `CONFIG_USB_ONBOARD_DEV`, and `CONFIG_USB_LEDS_TRIGGER_USBPORT`.

## Integration Points
This file is the build hub for USB enumeration, hub management, HCD glue, URBs, user-facing usbfs/devio, sysfs, descriptors, quirks, notifications, PHY/port handling, tracing, and optional firmware integration.

## Risks
Because many files link into a single `usbcore` object, missing optional guards can produce unresolved symbols only under specific configs. `trace.o` requires a local include path for generated trace headers. Onboard-device support pulls an object from `../misc`, so path and symbol assumptions cross directory boundaries.

## Test and Build Signals
Build output should produce `usbcore` whenever `CONFIG_USB` is enabled. Configuration matrix tests should cover OF, PCI, ACPI, sideband, onboard-device, and USB port LED trigger combinations; link failures usually identify stale conditional object dependencies.
