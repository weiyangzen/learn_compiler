# Research: sources/llvm-project/libc/cmake/caches/armv8m.main-none-eabi.cmake

## Purpose
This cache preset configures a baremetal ARMv8-M Mainline libc runtimes build for `armv8m.main-none-eabi`.

## Important APIs/Data Structures
It sets `CMAKE_SYSTEM_PROCESSOR`, `RUNTIMES_TARGET_TRIPLE`, and C, CXX, and ASM flags including `-mfloat-abi=softfp`, `-march=armv8m.main+fp+dsp`, and `-mcpu=cortex-m33`.

## Control Flow
The file applies target-specific cached flags, then includes `baremetal_common.cmake`.

## Dependencies
It depends on the shared baremetal cache file and compiler support for ARMv8-M Mainline Cortex-M33 features.

## Integration Points
It provides a CMake cache for softfp ARMv8-M baremetal libc builds.

## Risks
Softfp ABI and FP/DSP feature assumptions must match the target runtime environment and any linked objects.

## Test/Build Signals
CMake should configure a full baremetal libc build with the `armv8m.main-none-eabi` triple.
