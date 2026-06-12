# Research: sources/llvm-project/libc/src/__support/time/windows/CMakeLists.txt

## Purpose
Registers Windows-specific internal time support targets.

## Important APIs/Data Structures
Defines `performance_counter` header library and `clock_gettime` object library.

## Control Flow
The file first registers the cached performance counter helper, then builds `clock_gettime.cpp` depending on that helper plus clock/timespec headers and support libraries.

## Dependencies
Depends on libc atomics, common support, errno/timespec/clock headers, OSUtil, limits, and Windows APIs used by the source files.

## Integration Points
Consumed by parent time CMake to provide `clock_gettime` on Windows.

## Risks
No `clock_settime` target is provided. Windows header inclusion requires careful macro setup in the source.

## Test/Build Signals
Windows builds should verify both targets and run clock tests for realtime, monotonic, process CPU, and thread CPU clocks.
