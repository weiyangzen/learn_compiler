# Research: sources/linux/tools/include/tools/be_byteshift.h

## Purpose

`be_byteshift.h` provides endian-stable unaligned big-endian load and store helpers for Linux tools.

## Important APIs and Data Structures

Important APIs are `__get_unaligned_be16()`, `__get_unaligned_be32()`, `__get_unaligned_be64()`, `__put_unaligned_be16()`, `__put_unaligned_be32()`, `__put_unaligned_be64()`, and public `get_unaligned_be*()`/`put_unaligned_be*()` wrappers.

## Control Flow

Get helpers assemble integer values by shifting individual bytes in big-endian order. Put helpers split integer values back into bytes from most significant to least significant.

## Dependencies

The header includes `<stdint.h>` and otherwise avoids architecture-specific unaligned access assumptions.

## Integration Points

Linux userspace tools can include this header when parsing binary formats, perf data, BPF records, or protocol fields with big-endian encoding.

## Risks

The helpers deliberately operate byte-by-byte; callers must pass buffers with enough bytes. Misusing big-endian helpers on little-endian data will silently produce byte-swapped values.

## Test and Build Signals

Signals include round-trip get/put tests for 16/32/64-bit values, unaligned address tests, and builds on architectures that fault on native unaligned loads.
