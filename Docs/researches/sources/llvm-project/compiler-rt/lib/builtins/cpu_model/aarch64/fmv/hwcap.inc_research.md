# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/hwcap.inc

## Purpose
Maps AArch64 HWCAP/HWCAP2 bits into function multiversioning feature bits.

## Important APIs/Data Structures
Defines feature-setting helpers around `setCPUFeature` and consumes `AARCH64_ISA_*` values from `hwcap.inc`. The data shape is a bitset in `__aarch64_cpu_features.features`.

## Control Flow
The code inspects hardware capability words and sets FMV bits for scalar, SIMD, crypto, SVE, SME, and related architectural features. It is included before OS-specific auxv readers so the mapping logic can be reused.

## Dependencies
Depends on `sys/auxv.h` availability macro handling and the listed `aarch64/hwcap.inc` constants.

## Integration Points
Used by Android, Linux, FreeBSD, and OpenBSD FMV initialization fragments.

## Risks
Incorrect HWCAP mapping enables code paths unsupported by the CPU or hides valid optimized paths. Feature dependencies must remain aligned with compiler FMV names.

## Test/Build Signals
Build with HWCAP constants available; runtime tests should feed known capability words and verify expected feature bits.
