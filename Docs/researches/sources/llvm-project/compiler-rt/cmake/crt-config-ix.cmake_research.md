# Research: sources/llvm-project/compiler-rt/cmake/crt-config-ix.cmake

## Purpose
This configuration file determines whether compiler-rt CRT startup libraries can be built for the current non-Apple target. It is smaller than the full runtime matrix and focuses on CRT-supported architectures and Linux/SerenityOS availability.

## Important APIs/Data Structures
It probes flags such as `COMPILER_RT_HAS_FPIC_FLAG`, `COMPILER_RT_HAS_STD_C11_FLAG`, `COMPILER_RT_HAS_WNO_PEDANTIC`, and profile/LTO disabling flags. Architecture sets include `ALL_CRT_SUPPORTED_ARCH`, `CRT_SUPPORTED_ARCH`, and family variables for ARM, Hexagon, x86, LoongArch, MIPS, PowerPC, RISC-V, and VE. The final availability switch is `COMPILER_RT_HAS_CRT`.

## Control Flow
The file enables compile-only tests, runs builtin-style compiler flag probes, sets `OS_NAME`, defines CRT architecture groups, and includes `CompilerRTUtils`. For non-Apple builds it optionally runs `test_targets` in standalone CRT mode, filters the supported architectures, prints them, and sets `COMPILER_RT_HAS_CRT` when supported architectures exist on Linux or SerenityOS without `LLVM_USE_SANITIZER`.

## Dependencies
It includes `BuiltinTests`, `CheckCSourceCompiles`, and `CompilerRTUtils`. It depends on `test_targets` from the base configuration when standalone probing is needed.

## Integration Points
CRT library CMake files consume `CRT_SUPPORTED_ARCH` and `COMPILER_RT_HAS_CRT` to decide whether startup object libraries should be added.

## Risks
The file references `SPARC` and `SPARCV9` in `ALL_CRT_SUPPORTED_ARCH` without defining them locally, relying on broader CMake context or producing empty additions. CRT availability is deliberately restricted by OS and sanitizer-use checks, so enabling it on new systems requires updating these predicates.

## Test/Build Signals
Configure output includes `Supported architectures for crt: ...`. A true `COMPILER_RT_HAS_CRT` should result in CRT startup object targets being added on supported Linux or SerenityOS builds.
