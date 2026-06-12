# Research: sources/linux/tools/include/tools/le_byteshift.h

## Purpose

`le_byteshift.h` provides endian-stable unaligned little-endian load and store helpers for Linux tools.

## Important APIs and Data Structures

Important APIs are `__get_unaligned_le16()`, `__get_unaligned_le32()`, `__get_unaligned_le64()`, `__put_unaligned_le16()`, `__put_unaligned_le32()`, `__put_unaligned_le64()`, and public `get_unaligned_le*()`/`put_unaligned_le*()` wrappers.

## Control Flow

Get helpers assemble integer values by shifting bytes in little-endian order. Put helpers write least significant bytes first.

## Dependencies

The header includes `<stdint.h>` and avoids native unaligned memory access.

## Integration Points

Linux tools use these helpers for portable parsing of little-endian binary formats, perf data, and other kernel/user ABI records.

## Risks

Callers must supply buffers of the correct size. Using little-endian helpers on big-endian encoded data silently gives wrong values.

## Test and Build Signals

Signals include round-trip get/put tests, unaligned pointer tests, and builds on strict-alignment architectures.
