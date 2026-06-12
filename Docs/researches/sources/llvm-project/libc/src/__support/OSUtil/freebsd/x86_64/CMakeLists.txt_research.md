# Research: sources/llvm-project/libc/src/__support/OSUtil/freebsd/x86_64/CMakeLists.txt

## Purpose
Declares the FreeBSD x86_64 syscall header library.

## Important APIs/Data Structures
The target is `freebsd_x86_64_util` with `syscall.h`.

## Control Flow
CMake directly creates the header library.

## Dependencies
It depends on common support.

## Integration Points
FreeBSD `syscall.h` includes this architecture header for x86_64 targets.

## Risks
Parent CMake depends on the exact target name.

## Test/Build Signals
FreeBSD x86_64 builds should verify this target is available and included by `freebsd_util`.
