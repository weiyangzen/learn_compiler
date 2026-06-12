# Research: sources/llvm-project/libc/cmake/caches/baremetal_common.cmake

## Purpose
This shared cache fragment applies common settings for LLVM libc baremetal runtimes builds.

## Important APIs/Data Structures
It sets `CMAKE_SYSTEM_NAME`, `CMAKE_TRY_COMPILE_TARGET_TYPE`, `LLVM_ENABLE_RUNTIMES`, `LLVM_INCLUDE_TESTS`, compiler-works cache values, sysroot/find-root modes, compiler target triples, `LLVM_DEFAULT_TARGET_TRIPLE`, `LIBC_TARGET_TRIPLE`, and `LLVM_LIBC_FULL_BUILD`.

## Control Flow
Architecture-specific cache presets set `RUNTIMES_TARGET_TRIPLE`, then include this file to convert that triple into compiler and libc target settings and to disable tests for baremetal configuration.

## Dependencies
It expects `RUNTIMES_TARGET_TRIPLE` to be defined by the includer and depends on CMake runtimes infrastructure.

## Integration Points
All listed ARM and RISC-V baremetal presets share this file to avoid duplicating no-OS build policy.

## Risks
It marks C and CXX compilers as working and uses static-library try-compile, which avoids link checks but can hide toolchain/linker problems until later build stages.

## Test/Build Signals
CMake cache entries should show `Generic` system name, `libc` as the only enabled runtime, tests disabled, and full libc build enabled.
