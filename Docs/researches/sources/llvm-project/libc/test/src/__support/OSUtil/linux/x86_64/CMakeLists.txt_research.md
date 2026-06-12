# Research: sources/llvm-project/libc/test/src/__support/OSUtil/linux/x86_64/CMakeLists.txt

## Purpose
This CMake file registers the x86_64 Linux syscall support signature test.

## Important APIs/Data Structures
It defines `syscall_test` in the `libc-osutil-tests` suite with source `syscall_test.cpp`, compile option `-Wno-unused-variable`, and dependency `libc.src.__support.OSUtil.osutil`.

## Control Flow
There is a single unconditional `add_libc_test` call for this architecture directory.

## Dependencies
It depends on the libc OSUtil support target and CMake test infrastructure.

## Integration Points
This file is reached from the Linux OSUtil CMake file when `LIBC_TARGET_ARCHITECTURE` is `x86_64`.

## Risks
The compile warning suppression is necessary because the C++ file intentionally declares unused callable variables as signature tests. Removing it could turn warnings into build failures in strict configurations.

## Test/Build Signals
Successful configuration and compilation indicate x86_64 syscall support headers expose the expected templated signatures.
