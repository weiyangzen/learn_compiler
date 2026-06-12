# Research: sources/llvm-project/libc/src/__support/time/darwin/CMakeLists.txt

## Purpose
Registers Darwin's internal `clock_gettime` implementation target.

## Important APIs/Data Structures
Defines the `clock_gettime` object library with `clock_gettime.cpp` and shared header `../clock_gettime.h`.

## Control Flow
The file unconditionally adds the Darwin object target when the parent includes this subdirectory.

## Dependencies
Depends on common support, error handling, and `timeval`/`timespec` type headers.

## Integration Points
Consumed by the parent time CMake file as `libc.src.__support.time.${LIBC_TARGET_OS}.clock_gettime`.

## Risks
Only gettime is registered; no settime target exists in this directory.

## Test/Build Signals
Darwin builds should verify this target is aliased by the parent `clock_gettime` target and that realtime clock tests link.
