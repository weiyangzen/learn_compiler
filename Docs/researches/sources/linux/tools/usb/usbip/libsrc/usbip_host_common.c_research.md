# Research: sources/linux/tools/usb/usbip/libsrc/usbip_host_common.c

## Purpose

`usbip_host_common.c` implements generic exported-device enumeration, lifecycle, lookup, refresh, and socket export logic shared by physical host and vUDC backends.

## Important APIs/Data Structures

`usbip_generic_driver_open()`, `usbip_generic_driver_close()`, `usbip_generic_refresh_device_list()`, `usbip_export_device()`, and `usbip_generic_get_device()` are the public helpers.

## Control Flow

Opening creates a libudev context and scans the backend subsystem. Matching devices are converted into `struct usbip_exported_device` instances and linked into the driver's list. Export writes the accepted socket fd to the device's `usbip_sockfd` sysfs attribute when status allows.

## Dependencies

It depends on libudev enumeration, backend callbacks, list helpers, shared USB metadata readers, and sysfs write helpers.

## Integration Points

`host_driver` and `device_driver` both delegate their common operations here; `usbipd` consumes the resulting exported-device list.

## Risks

Device lists are rebuilt from sysfs and can race with hotplug. Export behavior depends on kernel driver status values and writable sysfs attributes.

## Test/Build Signals

Runtime signals include `usbipd` devlist replies, successful `OP_REQ_IMPORT`, and status-specific failures such as busy or error devices.
