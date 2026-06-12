# Research: sources/llvm-project/libc/src/stdio/baremetal/ferror.cpp

## Purpose
This file provides the baremetal `ferror` entrypoint. It is currently a stub because baremetal stdio does not maintain per-stream EOF or error flags.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION(int, ferror, (::FILE *stream))`.
- Accepts a `FILE *` only to match the public API; the parameter is unused.
- Returns `0` unconditionally.

## Control Flow
The function discards the stream argument and returns `0`. A TODO notes the absence of an embedding API for this status query.

## Dependencies
It depends on the public `ferror.h` header, FILE type header, common support, and libc configuration macros.

## Integration Points
The baremetal CMake target uses this file as the platform implementation selected by top-level stdio aliasing.

## Risks
Programs cannot observe EOF or error state through this implementation, so portable code that relies on `ferror` after failed reads may behave differently on baremetal. Future embedding APIs must preserve the public signature while adding real state.

## Test/Build Signals
Current tests should expect zero for any stream. Build coverage should ensure the stub satisfies the entrypoint for baremetal without dragging in the generic `File` abstraction.
