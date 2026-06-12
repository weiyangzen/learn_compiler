# Research: sources/linux/tools/include/linux/unaligned.h

## Purpose

`unaligned.h` provides endian-aware helpers for reading and writing unaligned integer fields in tools code. It wraps generic unaligned access with Linux-style names for 16-, 24-, 32-, 48-, and 64-bit values.

## Important APIs/Data Structures

Generic macros are `get_unaligned(ptr)` and `put_unaligned(val, ptr)`. Endian helpers include `get_unaligned_le16/32/64`, `put_unaligned_le16/32/64`, `get_unaligned_be16/32/64`, `put_unaligned_be16/32/64`, `get_unaligned_be24`, `get_unaligned_le24`, `put_unaligned_be24`, `put_unaligned_le24`, `put_unaligned_be48`, and `get_unaligned_be48`.

## Control Flow

Most helpers are straight-line conversions: read unaligned storage through `__get_unaligned_t()`, convert with `le16_to_cpu()`/`be32_to_cpu()`-style functions, or assemble/disassemble byte arrays manually for 24- and 48-bit widths.

## Dependencies

The header includes `<vdso/unaligned.h>`, which supplies low-level unaligned access and endian conversion helpers used by these wrappers. It also relies on Linux integer aliases such as `u8`, `u16`, `u32`, and `u64`.

## Integration Points

It integrates binary parsers, perf data readers, network/protocol decoders, and file-format code that must safely access packed fields without assuming host alignment.

## Risks

The helpers do not validate buffer length; callers must ensure enough bytes are available. Generic `typeof(*(ptr))` macros are compiler-extension based. Endianness mistakes can produce plausible but wrong values.

## Test/Build Signals

Signals include compile coverage and tests reading/writing known byte sequences at intentionally unaligned addresses for little-endian, big-endian, 24-bit, and 48-bit cases.
