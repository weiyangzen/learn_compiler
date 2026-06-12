# Research: sources/linux/tools/usb/usbip/libsrc/usbip_host_common.h

## Purpose

`usbip_host_common.h` defines the generic driver abstraction used by usbip host and device-mode backends.

## Important APIs/Data Structures

Important types are `struct usbip_host_driver_ops`, `struct usbip_host_driver`, and `struct usbip_exported_device`. Inline APIs include `usbip_driver_open()`, `usbip_driver_close()`, `usbip_refresh_device_list()`, and `usbip_get_device()`.

## Control Flow

Backends fill an ops table and subsystem name; callers use the inline wrappers, which dispatch to backend methods or return unsupported results.

## Dependencies

It depends on libudev, errno, list primitives, common USB metadata, and sysfs helpers.

## Integration Points

This header is the contract between `usbipd.c`, backend driver definitions, and the generic implementation in `usbip_host_common.c`.

## Risks

Flexible-array `uinf[]` allocation must match `bNumInterfaces`. Missing ops produce `-EOPNOTSUPP` or `NULL`, so callers must check results.

## Test/Build Signals

Build success and correct operation of both `host_driver` and `device_driver` validate the abstraction.
