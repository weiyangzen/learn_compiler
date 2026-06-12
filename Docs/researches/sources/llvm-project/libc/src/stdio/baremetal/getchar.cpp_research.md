# Research: sources/llvm-project/libc/src/stdio/baremetal/getchar.cpp

## Purpose
This file implements baremetal `getchar`, reading one byte from `stdin` through the internal baremetal read hook.

## Important APIs/Data Structures
- Exports the `getchar` stdio entrypoint.
- Uses `read_internal` from `file_internal.h`.
- Writes hook errors to `libc_errno` and returns `EOF` on short read.

## Control Flow
The function allocates an unsigned byte, calls `read_internal` for one byte, records any error, and returns `EOF` unless exactly one byte was read. On success it returns the byte value promoted to `int`.

## Dependencies
It depends on stdio macros for `EOF`, FILE types where applicable, `libc_errno`, libc common/config support, and baremetal `file_internal`.

## Integration Points
This is part of the baremetal input stack and shares ungetc handling with `fgets`, `fread`, and scanf internals through `read_internal`.

## Risks
EOF and error are collapsed to `EOF` at the API return level, while `ferror` is a stub, so callers may not distinguish conditions except via `libc_errno`. The implementation assumes the embedding read hook follows the negative-error convention.

## Test/Build Signals
Tests should cover successful single-byte reads, short/zero reads, hook errors setting `libc_errno`, and consumption of a previously pushed ungetc byte.
