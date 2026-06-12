# Research: sources/linux/include/linux/unaligned.h

## Purpose
This header provides generic unaligned load/store helpers for native, little-endian, big-endian, 24-bit, and 48-bit integer fields.

## Important APIs/Data Structures
Main APIs are `get_unaligned`, `put_unaligned`, endian-specific 16/32/64 helpers, 24-bit helpers, and big-endian 48-bit helpers. It builds on typed packed-struct access from `packed_struct.h` and byteorder conversion helpers.

## Control Flow
Inline functions perform a packed unaligned access and then convert endianness, or manually assemble/disassemble nonstandard 24-bit and 48-bit values byte by byte.

## Dependencies
It includes `linux/unaligned/packed_struct.h`, `asm/byteorder.h`, and `vdso/unaligned.h`.

## Integration Points
Protocol parsers, device descriptors, firmware formats, and filesystems use this when wire data is not naturally aligned.

## Risks
Callers must supply valid memory for the full width. Manual 24-bit/48-bit helpers assume byte-addressable buffers and correct endian interpretation.

## Test/Build Signals
Build coverage is broad in parser-heavy code. Runtime signals include endian-sensitive descriptor parsing and architecture tests where unaligned native loads would otherwise fault.
