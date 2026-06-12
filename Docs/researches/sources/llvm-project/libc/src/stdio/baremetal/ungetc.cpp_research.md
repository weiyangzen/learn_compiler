# Research: sources/llvm-project/libc/src/stdio/baremetal/ungetc.cpp

## Purpose
This file implements baremetal `ungetc` by forwarding to the minimal pushback helper in `file_internal`.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION(int, ungetc, (int c, FILE *stream))`.
- Calls `ungetc_internal(c, stream)`.
- Uses the shared stdin-only one-byte state implemented in `file_internal.cpp`.

## Control Flow
The function simply delegates and returns the helper result, which is either the pushed character or `EOF` on rejection.

## Dependencies
It depends on `ungetc.h`, common support, and baremetal `file_internal.h`.

## Integration Points
The pushed byte is consumed by `read_internal`, so character, line, bulk, and scanf reads can observe it consistently.

## Risks
Only stdin supports pushback and only one byte can be stored. The global state is not synchronized across threads or independent stream abstractions.

## Test/Build Signals
Tests should cover successful stdin pushback, read-after-ungetc, failure on EOF, failure on non-stdin streams, and failure on double pushback.
