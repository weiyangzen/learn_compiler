# Research: sources/llvm-project/compiler-rt/cmake/Modules/AllSupportedArchDefs.cmake

## Purpose
This module defines compiler-rt architecture groups and the supported architecture sets for individual runtimes such as ASan, DFSan, libFuzzer, GWP-ASan, LSan, MSan, profile, TSan, UBSan, SafeStack, CFI, Scudo, XRay, ShadowCallStack, and ORC.

## Important APIs/data structures
- Base architecture variables include `AMDGPU`, `ARM64`, `ARM32`, `HEXAGON`, `X86`, `X86_64`, `LOONGARCH64`, `MIPS32`, `MIPS64`, `NVPTX`, `PPC32`, `PPC64`, `RISCV32`, `RISCV64`, `S390X`, `SPARC`, `SPARCV9`, `SPIRV64`, `WASM32`, `WASM64`, and `VE`.
- Runtime support variables include `ALL_ASAN_SUPPORTED_ARCH`, `ALL_DFSAN_SUPPORTED_ARCH`, `ALL_FUZZER_SUPPORTED_ARCH`, `ALL_PROFILE_SUPPORTED_ARCH`, `ALL_UBSAN_SUPPORTED_ARCH`, `ALL_XRAY_SUPPORTED_ARCH`, and others.
- Conditional variables include `OS_NAME`, `ARM64_32`, and platform-adjusted `ARM32`/`X86_64` lists.

## Control flow
- Defines default architecture aliases.
- Adjusts ARM bare-metal variants when `COMPILER_RT_PROFILE_BAREMETAL` is enabled.
- Rewrites architecture groups for Apple and extends ARM32 for Windows.
- Computes runtime-supported architecture sets with OS-specific branches for Windows, Linux, Android, Fuchsia, FreeBSD, Apple, and generic UNIX.

## Dependencies
- Depends on platform variables such as `APPLE`, `WIN32`, `ANDROID`, `UNIX`, `CMAKE_SYSTEM_NAME`, and `COMPILER_RT_PROFILE_BAREMETAL`.
- Consumed by later compiler-rt configuration modules that intersect these sets with actually targetable architectures.

## Integration points
- Establishes the support matrix used by `config-ix` and runtime subdirectories to decide which libraries/tests to build.
- Encodes policy about which architectures are expected for each runtime on each OS.

## Risks
- Architecture support changes are high impact because they enable or disable whole runtime builds.
- OS-specific branches can accidentally diverge from actual source/runtime support.
- Some architecture aliases differ by platform, especially Apple `arm64` vs generic `aarch64`.

## Test/build signals
- Configure signal: generated runtime arch lists contain expected values for the host/target platform.
- Build signal: compiler-rt attempts only supported runtime/architecture combinations and skips unsupported ones cleanly.
