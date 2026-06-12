# Research: sources/llvm-project/libc/test/src/__support/OSUtil/linux/CMakeLists.txt

## Purpose
This CMake file registers Linux-specific OSUtil tests and delegates to architecture-specific Linux tests when available.

## Important APIs/Data Structures
It conditionally calls `add_subdirectory(${LIBC_TARGET_ARCHITECTURE})`, then defines `sysinfo_test` and `vdso_test` in `libc-osutil-tests`. Dependencies include Linux sysinfo/vDSO support, osutil syscall support, libc open/close/unlink/write wrappers, signal wrappers, time and signal macros, and relevant type headers.

## Control Flow
The architecture subdirectory is added first if it exists. Then `sysinfo_test` and `vdso_test` are always registered for Linux targets.

## Dependencies
It depends on `LIBC_TARGET_ARCHITECTURE`, Linux OSUtil support targets, libc syscall wrappers, signal wrappers, and generated header targets.

## Integration Points
This file binds Linux support helpers for CPU count parsing, vDSO symbol discovery, and architecture syscall signatures into the libc OSUtil test suite.

## Risks
There is no runtime gating at CMake level for Linux kernel features used by vDSO tests; the C++ tests handle optional symbols by returning early. Missing architecture directories simply skip architecture-specific tests.

## Test/Build Signals
Configuration should produce Linux OSUtil tests plus architecture-specific tests, such as x86_64 syscall signature tests when that directory exists.
