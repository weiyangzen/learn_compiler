# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/windows.inc

## Purpose
Implements Windows AArch64 FMV feature detection using processor feature probes.

## Important APIs/Data Structures
Defines missing `PF_ARM_*` constants when SDKs lack them and calls Windows processor feature APIs to set `__aarch64_cpu_features.features`.

## Control Flow
The initializer checks each Windows processor-feature flag and maps available instructions such as SVE/SVE2, SHA, SM4, and related extensions into FMV bits.

## Dependencies
Depends on `windows.h`, `processthreadsapi.h`, and `stdint.h` within this fragment.

## Integration Points
Selected by `aarch64.c` for `_WIN32` AArch64 builds.

## Risks
Windows SDK version skew is significant; locally defined constants must match OS semantics. Unsupported APIs should result in clear bits, not false positives.

## Test/Build Signals
Build with old and new Windows SDKs. Runtime tests should compare feature flags against known hardware and Windows `IsProcessorFeaturePresent` behavior.
