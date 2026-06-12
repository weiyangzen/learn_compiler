# Research: sources/linux/tools/usb/usbip/libsrc/vhci_driver.h

## Purpose

`vhci_driver.h` defines client-side vhci driver structures and attach/detach APIs.

## Important APIs/Data Structures

Important types are `enum hub_speed`, `struct usbip_imported_device`, and `struct usbip_vhci_driver`; public functions cover open/close, refresh, free-port selection, attach, detach, and imported-device dump.

## Control Flow

Callers open the global driver, inspect `vhci_driver->idev[]`, perform an attach/detach operation, and close the driver.

## Dependencies

It depends on libudev, stdint, and `usbip_common.h` metadata definitions.

## Integration Points

The header is used by usbip client commands in `src` and is installed as a public usbip header.

## Risks

The global `vhci_driver` pointer makes the API stateful and not thread-safe. Callers must not use imported-device pointers after close.

## Test/Build Signals

Successful compilation of attach/detach/port commands and correct vhci runtime control validate this header.
