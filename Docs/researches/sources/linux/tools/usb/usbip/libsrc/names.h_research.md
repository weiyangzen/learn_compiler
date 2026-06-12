# Research: sources/linux/tools/usb/usbip/libsrc/names.h

## Purpose

`names.h` declares the raw usb.ids lookup and lifecycle functions implemented by `names.c`.

## Important APIs/Data Structures

It exposes lookup functions for vendor/product/class/subclass/protocol names plus `names_init()` and `names_free()`.

## Control Flow

Consumers initialize the name database once, perform read-only lookups through returned `const char *` pointers, then free the backing allocation pool.

## Dependencies

It depends on `<sys/types.h>` for `u_int8_t` and `u_int16_t`.

## Integration Points

It is included by `usbip_common.c`, which provides higher-level formatted wrappers for the rest of usbip.

## Risks

The header exposes raw pointers owned by the global names pool; callers must not free or retain them after `names_free()`.

## Test/Build Signals

Build success of `names.c` and `usbip_common.c` verifies declarations match implementations.
