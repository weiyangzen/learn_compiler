# Research: sources/llvm-project/compiler-rt/lib/CMakeLists.txt

## Purpose

`lib/CMakeLists.txt` is the top-level compiler-rt runtime build dispatcher, deciding which runtime subdirectories are added for the current configuration.

## Important APIs/Data Structures

The key CMake function is `compiler_rt_build_runtime(runtime)`, which checks `COMPILER_RT_HAS_<RUNTIME>`, handles special directory names for TSan deadlock detector and standalone Scudo, and calls `add_subdirectory()`. Configuration variables such as `COMPILER_RT_BUILD_SANITIZERS`, `COMPILER_RT_BUILD_XRAY`, `COMPILER_RT_BUILD_PROFILE`, and `COMPILER_RT_SANITIZERS_TO_BUILD` drive inclusion.

## Control Flow

CMake includes shared helper modules, conditionally adds `sanitizer_common`, builtins, interception, stats, lsan, ubsan, configured sanitizer runtimes, profile, ctx_profile, xray, fuzzer, memprof, orc, and finally always adds `scudo/standalone/fuzz`.

## Dependencies

The file depends on the `AddCompilerRT` and `SanitizerUtils` CMake modules plus configuration variables computed by the surrounding compiler-rt build.

## Integration Points

This file connects the global LLVM/compiler-rt CMake configuration to individual runtime libraries. Each sanitizer's own CMake file is only reached if this dispatcher includes its subdirectory.

## Risks

Runtime inclusion depends on multiple feature variables, so missing or incorrectly computed `COMPILER_RT_HAS_*` values silently skip subdirectories. The unconditional Scudo fuzz subdirectory is intentionally outside normal sanitizer gating and may surprise configuration changes.

## Test/Build Signals

CMake configuration output and generated targets are the primary signals. Expected builds should contain only enabled runtime targets, include sanitizer_common whenever sanitizers/XRay/memprof/ctx_profile require it, and include TSan `dd` or standalone Scudo through their special paths.
