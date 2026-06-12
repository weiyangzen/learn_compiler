# Research: sources/linux/include/rdma/iba.h

## Purpose
This header provides generic InfiniBand Architecture field access helpers for packed management packet formats. It turns declarative field-location macros into typed get/set operations with big-endian conversion and bitfield extraction.

## Important APIs/Data Structures
The important helpers are `_iba_get8/16/32/64`, `_iba_set8/16/32/64`, `IBA_GET`, `IBA_SET`, `IBA_GET_MEM`, `IBA_SET_MEM`, and `IBA_GET_MEM_PTR`. Field descriptor macros include `IBA_FIELD_BLOC`, `IBA_FIELD8_LOC`, `IBA_FIELD16_LOC`, `IBA_FIELD32_LOC`, `IBA_FIELD64_LOC`, and `IBA_FIELD_MLOC`.

## Control Flow
Callers define a field as a tuple of structure type, byte offset, bit mask, and access width. `IBA_GET` loads the appropriate endian-sized word and applies `FIELD_GET`; `IBA_SET` prepares a value with `FIELD_PREP` and updates only the masked bits. Memory field helpers copy multi-byte regions at the computed offset.

## Dependencies
It depends on Linux `bitfield.h`, `unaligned.h`, endian helpers, `GENMASK`, `FIELD_GET`, `FIELD_PREP`, `WARN_ON`, and `memcpy`. It does not include RDMA object types directly, but its macros are used by protocol-specific RDMA headers.

## Integration Points
`ibta_vol1_c12.h` builds the CM message field map on top of this header. Other management-packet definitions can use the same macros to avoid open-coded byte offsets and endian conversions.

## Risks
The macros assume the descriptor tuple is correct. A wrong byte offset, width, or mask silently reads or writes the wrong protocol bits. `IBA_SET_MEM` has an explicit FIXME because it does not clear trailing bytes when setting a shorter memory field, which can preserve stale packet data.

## Test/Build Signals
Compile-time signals come from macro expansion in packet-format headers and `BUILD_BUG_ON_ZERO` users. Runtime signals are protocol tests that encode and decode CM/MAD fields and compare exact wire bytes, especially for unaligned 64-bit fields and partial memory-field updates.
