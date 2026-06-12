# Research: sources/linux/tools/usb/usbip/libsrc/names.c

## Purpose

`names.c` parses a `usb.ids` database and provides lookup helpers for vendor, product, class, subclass, and protocol names.

## Important APIs/Data Structures

`names_init()`, `names_free()`, `names_vendor()`, `names_product()`, `names_class()`, `names_subclass()`, and `names_protocol()` are the exported functions.

## Control Flow

`names_init()` opens the configured database and calls `parse()`. The parser walks line-oriented usb.ids sections, adds recognized records into small hash tables, and ignores unsupported sections such as HID/HUT/language data. Allocations are tracked in a pool released by `names_free()`.

## Dependencies

It depends on libc file parsing, ctype/string helpers, the local `names.h`, and usbip logging macros from `usbip_common.h`.

## Integration Points

`usbip_common.c` wraps these lookups to format product and class strings used by `usbip list`, `usbip port`, and debug dumps.

## Risks

Hash tables are fixed at 16 buckets and globals are not thread-safe. Duplicate records are logged and ignored. The parser is tolerant but only understands the expected usb.ids text layout.

## Test/Build Signals

Test signals include successful parsing of the configured usb.ids file and meaningful vendor/product/class text in list output instead of unknown placeholders.
