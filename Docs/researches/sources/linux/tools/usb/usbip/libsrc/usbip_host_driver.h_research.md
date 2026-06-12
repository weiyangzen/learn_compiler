# Research: sources/linux/tools/usb/usbip/libsrc/usbip_host_driver.h

## Purpose

`usbip_host_driver.h` declares the physical USB host backend object.

## Important APIs/Data Structures

The exported API is `extern struct usbip_host_driver host_driver`.

## Control Flow

Consumers include this header and pass `host_driver` to generic driver wrappers or select it as the daemon's backend.

## Dependencies

It depends on shared usbip types from `usbip_common.h`, `list.h`, and `usbip_host_common.h`.

## Integration Points

`usbipd.c` uses this driver by default for normal USB/IP server mode.

## Risks

The header does not enforce module availability or binding state; runtime code must handle empty lists.

## Test/Build Signals

Successful daemon build and default `usbipd` startup validate this declaration.
