# Research: sources/linux/drivers/usb/gadget/u_os_desc.h

## Purpose

`u_os_desc.h` defines helpers for composing Microsoft OS descriptor extended properties in a byte buffer. It is a header-only utility used by gadget code that advertises OS-specific property metadata.

## Important APIs and Data Structures

The file defines offsets for extended property fields, property type constants such as `USB_EXT_PROP_UNICODE`, `USB_EXT_PROP_BINARY`, and integer property types, pointer helpers for each field, and put helpers for size, type, property name, binary data, and Unicode data.

## Control Flow

Callers allocate a descriptor buffer, then write fields in order. `usb_ext_prop_put_size()` and `usb_ext_prop_put_type()` store little-endian 32-bit values. `usb_ext_prop_put_name()` stores a UTF-16LE property-name length, converts a UTF-8 name, and appends a UTF-16 NUL. `usb_ext_prop_put_binary()` writes data length and copies raw bytes. `usb_ext_prop_put_unicode()` writes data length, converts a UTF-8 string to UTF-16LE, and appends a terminator.

## Dependencies

It depends on unaligned little-endian stores from `linux/unaligned.h` and UTF conversion from `linux/nls.h`.

## Integration Points

The header is included by gadget OS descriptor producers, especially configfs/composite function code that builds Windows-compatible extended property descriptors. It does not register anything itself.

## Risks

The helpers assume the caller sized the buffer correctly and supplied consistent property-name length and data length values. UTF conversion failures propagate as negative return values only from the name and Unicode helpers. Pointer helpers are raw offset arithmetic and provide no bounds checking.

## Test and Build Signals

Build signal is any OS-descriptor-producing gadget code compiling with this header. Unit-style checks should verify little-endian field layout, UTF-16LE conversion and terminators, binary data placement after variable name length, and error propagation from invalid UTF-8 inputs.
