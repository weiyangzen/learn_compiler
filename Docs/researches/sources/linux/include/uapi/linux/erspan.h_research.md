# Research: sources/linux/include/uapi/linux/erspan.h

## Purpose
This header defines userspace metadata structures for ERSPAN tunnel metadata mode.

## Important APIs/data structures
`struct erspan_md2` represents ERSPAN version 2 metadata with timestamp, security group tag, hardware ID bits, frame type, platform bit, overflow bit, granularity, and direction bit. Bitfield order depends on `__LITTLE_ENDIAN_BITFIELD` versus `__BIG_ENDIAN_BITFIELD`. `struct erspan_metadata` carries a version and a union of version 1 index metadata or version 2 `erspan_md2` metadata.

## Control flow
Userspace or tunnel metadata plumbing selects an ERSPAN version, fills either the version 1 index or version 2 metadata fields, and passes the metadata along with tunnel configuration or packet metadata. Consumers branch on `version` before reading the union.

## Dependencies
The header includes `linux/types.h` for `__beXX` types and `asm/byteorder.h` for endian-specific bitfield macros.

## Integration points
It integrates with Linux tunnel devices and userspace network configuration or packet metadata APIs that support ERSPAN metadata mode.

## Risks
The bitfield layout is endian-dependent, and the header emits a preprocessor error if byte-order macros are unavailable. Consumers must not read the wrong union member for the selected ERSPAN version. Network byte-order fields require appropriate conversion when displayed or interpreted.

## Test/build signals
Build tests should compile on little-endian and big-endian configurations to verify bitfield layout selection. Runtime or serialization tests should encode known version 1 and version 2 metadata values and confirm the expected wire bytes.
