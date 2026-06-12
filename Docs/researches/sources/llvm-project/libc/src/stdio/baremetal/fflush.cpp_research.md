# Research: sources/llvm-project/libc/src/stdio/baremetal/fflush.cpp

## Purpose
This file implements baremetal `fflush` as a no-op because the baremetal stdio layer uses unbuffered I/O.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION(int, fflush, (::FILE *stream))`.
- Accepts null or non-null streams but ignores the argument.
- Returns success (`0`) unconditionally.

## Control Flow
The function casts away the unused stream parameter and returns `0`. A TODO marks the potential future embedding API for flush behavior.

## Dependencies
It depends on `fflush.h` and common libc support only.

## Integration Points
Baremetal stdio output functions call write hooks directly, so this entrypoint satisfies C/POSIX API availability without a buffering backend.

## Risks
If an embedding layer adds buffering below LLVM libc, this no-op will not flush it. Code expecting `fflush(nullptr)` to force all output to hardware cannot rely on that unless the lower hook is itself synchronous.

## Test/Build Signals
Tests should verify success for null and ordinary baremetal streams. Integration tests should confirm write hooks are invoked immediately by output functions.
