# Research: sources/llvm-project/libc/src/__support/threads/darwin/CMakeLists.txt

## Purpose
Registers Darwin-specific threading support targets.

## Important APIs/Data Structures
Defines the `futex_utils` header library for Darwin when the OS utility target exists.

## Control Flow
The CMake file returns early if `libc.src.__support.OSUtil.osutil` is unavailable. Otherwise it adds the Darwin futex header target with dependencies on atomic, limits, optional, OS utilities, syscall headers, and mutex common support.

## Dependencies
Depends on the OS utility target and libc support headers required by Darwin futex emulation.

## Integration Points
Feeds the parent threads CMake file, allowing generic `threads/futex_utils.h` to select Darwin futex support.

## Risks
An early return suppresses all Darwin thread futex support, which in turn prevents raw mutex and condition variable targets from being created.

## Test/Build Signals
Darwin build configuration should verify that this target exists and that parent targets such as `raw_mutex` and `CndVar` can consume it.
