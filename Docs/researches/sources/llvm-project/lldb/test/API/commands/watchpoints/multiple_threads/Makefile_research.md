# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_threads/Makefile

## Purpose
This makefile enables threaded C++ compilation for the multiple-threads watchpoint fixture.

## Important APIs/Data Structures
Important build variables are `ENABLE_THREADS := YES` and `CXX_SOURCES := main.cpp`; shared rules come from `include Makefile.rules`.

## Control Flow
The LLDB harness compiles `main.cpp` with thread support enabled, then the Python test runs the resulting executable and synchronizes with its source markers.

## Dependencies
Depends on the adjacent C++ source and LLDB's shared make rules for thread-enabled builds.

## Integration Points
Used by `TestWatchpointMultipleThreads.py`, which requires a real `std::thread` inferior and pseudo-barrier support.

## Risks
- Omitting `ENABLE_THREADS` can break linking or runtime behavior.
- Changing the source selection disconnects the Python test from expected markers and globals.

## Test and Build Signals
- C++ thread-enabled build succeeds.
- Runtime watchpoint behavior is validated by the Python test.
