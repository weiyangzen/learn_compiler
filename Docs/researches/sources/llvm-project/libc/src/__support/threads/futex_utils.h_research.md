# Research: sources/llvm-project/libc/src/__support/threads/futex_utils.h

## Purpose
Provides the generic include shim that selects the platform-specific futex implementation.

## Important APIs/Data Structures
Exports whatever `Futex` and `FutexWordType` are defined by the selected platform header.

## Control Flow
Uses preprocessor checks: Linux includes `threads/linux/futex_utils.h`, Apple includes `threads/darwin/futex_utils.h`.

## Dependencies
Depends on platform macros and the platform futex headers.

## Integration Points
Included by raw mutex, condition variable, raw rwlock, and other synchronization code that should not include platform futex paths directly.

## Risks
Unsupported platforms receive no futex definition from this shim. Adding another OS requires updating both this file and the CMake target graph.

## Test/Build Signals
The main signal is platform build success for synchronization targets. Include-order tests should ensure users can include this header without manually selecting a platform header.
