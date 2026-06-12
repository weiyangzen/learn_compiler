# Research: sources/linux/include/linux/flat.h

## Purpose
This header defines the binary format structures and flags for uClinux flat-format executables. It describes the current flat header and retains compatibility definitions for older flat relocation records.

## Important APIs/Data Structures
- `FLAT_VERSION` is the current format version.
- `struct flat_hdr` stores magic, revision, text/data/BSS offsets, stack size, relocation table offset/count, flags, build date, and reserved filler. Multi-byte fields are big-endian/network order.
- `FLAT_FLAG_RAM`, `FLAT_FLAG_GOTPIC`, `FLAT_FLAG_GZIP`, `FLAT_FLAG_GZDATA`, and `FLAT_FLAG_KTRACE` describe loader behavior.
- `OLD_FLAT_VERSION` and `OLD_FLAT_RELOC_TYPE_*` support legacy tooling.
- `flat_v2_reloc_t` decodes old relocation records into a signed 30-bit offset and two-bit relocation type with bitfield order selected by architecture endianness.

## Control Flow
The binary loader reads the flat header, byte-swaps fields from network order, uses offsets to locate segments and relocation records, applies flags for RAM/PIC/compression/debug handling, and may decode old relocation records through the compatibility union.

## Dependencies
The header relies on Linux endian typedefs such as `__be32`, `__u32`, and bitfield-order macros provided by architecture headers included by users.

## Integration Points
It is consumed by binfmt flat loading code and by compatibility paths for older uClinux flat toolchains.

## Risks
The file format is ABI-like; field ordering and endian semantics cannot change without breaking existing binaries. Old relocation bitfields are sensitive to architecture bitfield order, and the header emits a preprocessor error when ordering is unknown. Compression flags affect which parts of the binary the loader can execute in place.

## Test/Build Signals
Build signals include architecture bitfield definitions and flat loader compilation. Runtime tests should load current and old-format flat binaries, verify big-endian field decoding, relocation counts, compressed payload handling, and behavior of each flag.
