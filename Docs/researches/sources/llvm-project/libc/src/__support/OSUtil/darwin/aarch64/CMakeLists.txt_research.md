# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/aarch64/CMakeLists.txt

## Purpose
Declares the Darwin AArch64 syscall header library.

## Important APIs/Data Structures
The target is `darwin_aarch64_util` with `syscall.h`.

## Control Flow
CMake directly creates the header library for this architecture.

## Dependencies
It depends on common support.

## Integration Points
Darwin `syscall.h` includes this architecture header when targeting ARM.

## Risks
The parent target assumes this exact target name for dependency wiring.

## Test/Build Signals
Build should validate that AArch64 Darwin selects this target and other Darwin architectures fail or add their own equivalents.
