# Research: sources/linux/tools/usb/usbip/libsrc/usbip_host_driver.c

## Purpose

`usbip_host_driver.c` implements the physical USB device backend for exporting devices bound to `usbip-host`.

## Important APIs/Data Structures

`host_driver` is the exported driver object; `is_my_device()` recognizes libudev devices whose driver is `usbip-host`; `usbip_host_driver_open()` initializes the list through generic code.

## Control Flow

Opening resets counters and the exported-device list, then asks the generic layer to enumerate the `usb` subsystem and build entries for devices owned by the usbip-host kernel driver.

## Dependencies

It depends on libudev, generic host-common helpers, `read_usb_device()`, and `read_usb_interface()` from `usbip_common.c`.

## Integration Points

`usbipd` uses this as its default driver, and `usbip bind` prepares devices so this backend can discover them.

## Risks

No devices appear unless modules are loaded and devices are bound to usbip-host. Hotplug and binding changes require refresh before serving requests.

## Test/Build Signals

Signals include `usbipd` finding exported physical devices and `usbip list -r` exposing them to clients.
