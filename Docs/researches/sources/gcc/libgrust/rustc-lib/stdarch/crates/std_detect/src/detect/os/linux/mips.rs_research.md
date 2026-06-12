# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/mips.rs

## Purpose
This module provides minimal Linux MIPS runtime feature detection, currently only recognizing the MSA SIMD extension from auxv.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- `Feature::msa`.

## Control Flow
The detector allocates a default cache initializer, then calls `auxvec::auxv()`. If that succeeds, it tests `hwcap` bit 1 and sets `Feature::msa` accordingly, then returns immediately. If auxv parsing fails, it returns the default initializer. A comment notes that `/proc/cpuinfo` fallback is still TODO.

## Dependencies
- `super::auxvec`.
- `crate::detect::{bit, cache, Feature}`.

## Integration Points
Linux `mod.rs` routes both `mips` and `mips64` architectures through this module. Its narrow output is enough for higher-level MSA-specific intrinsics to guard themselves.

## Risks
- No fallback path means environments without usable auxv always appear to lack MSA.
- The comment references ARM64 hwcap documentation, hinting at weak local documentation quality.

## Test/Build Signals
MIPS verification in `stdarch-verify/tests/mips.rs` focuses on intrinsic signature coverage rather than this detector directly, so runtime detector coverage here is relatively light.
