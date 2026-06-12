# Research: sources/linux/tools/usb/usbip/libsrc/usbip_device_driver.h

## Purpose

`usbip_device_driver.h` declares the virtual-device usbip host driver object.

## Important APIs/Data Structures

The exported API is `extern struct usbip_host_driver device_driver`.

## Control Flow

A daemon or caller includes the header and selects `device_driver` when operating in USB device/vUDC mode.

## Dependencies

It depends on `usbip_common.h`, `usbip_host_common.h`, and `list.h` for shared types.

## Integration Points

`usbipd.c` uses it when `--device` is supplied.

## Risks

The header intentionally hides implementation details; misuse is mainly selecting this driver when the vUDC kernel module/sysfs support is absent.

## Test/Build Signals

Build success of `usbipd.c` and runtime selection with `usbipd --device` validate the declaration.
