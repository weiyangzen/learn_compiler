# Research: sources/llvm-project/libc/test/src/__support/threads/darwin/CMakeLists.txt

## Purpose
Registers the Darwin-specific mutex support test under the common thread support test suite.

## Important APIs/Data Structures
Uses `add_libc_test` to define `mutex_test` with source `mutex_test.cpp` in suite `libc-support-threads-tests`.

## Control Flow
CMake unconditionally declares the Darwin mutex test when the Darwin subdirectory is selected by the parent.

## Dependencies
Depends on `libc.src.__support.threads.mutex`, Darwin futex utilities, and Darwin clock-gettime support.

## Integration Points
Connects Darwin thread primitives to the shared libc support-thread test suite selected via `${LIBC_TARGET_OS}`.

## Risks
The test depends on Darwin-specific support targets and will not configure if the parent selects this directory before those targets exist.

## Test/Build Signals
Configuration should register a single `mutex_test` binary for Darwin support threads.
