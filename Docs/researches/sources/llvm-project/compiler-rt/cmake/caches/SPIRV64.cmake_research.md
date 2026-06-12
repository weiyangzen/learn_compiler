# Research: sources/llvm-project/compiler-rt/cmake/caches/SPIRV64.cmake

## Purpose
This cache preset configures compiler-rt for SPIR-V 64-bit target builds. It is a minimal builtins-focused preset with tests and most runtime families disabled.

## Important APIs/Data Structures
It sets `COMPILER_RT_INCLUDE_TESTS=OFF`, `COMPILER_RT_DEFAULT_TARGET_ONLY=ON`, `COMPILER_RT_BUILD_BUILTINS=ON`, `COMPILER_RT_BAREMETAL_BUILD=ON`, and disables CRT, sanitizers, XRay, libFuzzer, profile, MemProf, ORC, GWP-ASan, Scudo-with-LLVM-libc, and profile baremetal.

## Control Flow
There is no branching. All effects come from cache values consumed by later configure files.

## Dependencies
The preset relies on an explicitly configured SPIR-V compiler target and GPU/default-target handling in `construct_compiler_rt_default_triple`.

## Integration Points
It feeds builtins configuration and avoids runtime families that are not meaningful for this target. `builtin-config-ix.cmake` contains the `SPIRV64` architecture entry that this preset is intended to select.

## Risks
With tests off and profile off, validation is limited to configure and build success. The default-target-only requirement means a missing or mismatched `CMAKE_C_COMPILER_TARGET` blocks configuration.

## Test/Build Signals
Expected configure signals are a `spirv64` default architecture and builtins-only supported-architecture output. Build artifacts should exclude sanitizer and profile libraries.
