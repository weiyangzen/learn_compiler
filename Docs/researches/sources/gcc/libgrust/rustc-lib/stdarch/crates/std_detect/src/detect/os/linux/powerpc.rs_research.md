# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/powerpc.rs

## Purpose
This file detects Linux PowerPC runtime SIMD capabilities, preferring auxv and falling back to a limited `/proc/cpuinfo` heuristic.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- `Feature::{altivec, vsx, power8}`.
- `cpuinfo::CpuInfo` fallback for `altivec`.

## Control Flow
The detector first checks auxv. It treats PowerPC capability constants as masks rather than bit indexes, enabling Altivec from `hwcap & 0x10000000`, VSX from `hwcap & 0x00000080`, and POWER8 from `hwcap2 & 0x80000000`. If auxv is unavailable, it parses `/proc/cpuinfo` and treats the `cpu` field containing `altivec` as evidence for Altivec only.

## Dependencies
- `super::{auxvec, cpuinfo}`.
- `crate::detect::{cache, Feature}`.

## Integration Points
The Linux dispatcher uses this module for both `powerpc` and `powerpc64`, letting public detection macros gate Altivec/VSX/POWER8-specific code paths.

## Risks
- The cpuinfo fallback cannot recover VSX or POWER8, so detection fidelity drops sharply without auxv.
- Comments explicitly warn that PowerPC capability values are masks, making copy/paste of `bit::test` logic unsafe here.

## Test/Build Signals
`cpuinfo.rs` contains PowerPC-specific parser fixtures, and `cpu-detection.rs` exercises PowerPC macro output on Linux targets.
