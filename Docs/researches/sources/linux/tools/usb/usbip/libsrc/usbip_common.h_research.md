# Research: sources/linux/tools/usb/usbip/libsrc/usbip_common.h

## Purpose

`usbip_common.h` defines the shared constants, logging macros, USB/IP status codes, and packed USB metadata structures used across the usbip tools.

## Important APIs/Data Structures

Key data structures are `struct usbip_usb_device` and `struct usbip_usb_interface`; key macros include module names, sysfs constants, status codes, `err()`, `info()`, `dbg()`, and `BUG()`.

## Control Flow

Translation units include this header to share protocol-visible layouts and logging behavior. The runtime logging flags decide whether messages go to stderr, syslog, and debug output.

## Dependencies

It depends on libudev, stdint/libc headers, syslog, `linux/usb/ch9.h`, and `linux/usbip.h`.

## Integration Points

The header is installed publicly by the top-level Automake file and is consumed by `libsrc` and `src` usbip components.

## Risks

The packed structs are part of the network protocol; layout changes affect compatibility. Logging macros rely on `PROGNAME` and global flags.

## Test/Build Signals

Build success across all usbip binaries and protocol interoperability with the kernel USB/IP implementation validate this header.
