# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/fuchsia.inc

## Purpose
Implements Fuchsia-specific AArch64 FMV feature detection through Zircon feature syscalls.

## Important APIs/Data Structures
Uses Zircon feature types and `setCPUFeature` to fill `__aarch64_cpu_features.features`.

## Control Flow
The initializer queries Zircon for CPU feature sets and translates returned flags into compiler-rt FMV bits.

## Dependencies
Depends on `zircon/features.h` and `zircon/syscalls.h` in this include fragment plus surrounding AArch64 feature definitions.

## Integration Points
Included by `aarch64.c` for `__Fuchsia__` targets.

## Risks
Zircon feature enum changes need mapping updates. Query failures should leave conservative bits rather than enabling unsupported dispatch.

## Test/Build Signals
Build in the Fuchsia SDK and run feature detection tests on devices/emulators with known AArch64 capabilities.
