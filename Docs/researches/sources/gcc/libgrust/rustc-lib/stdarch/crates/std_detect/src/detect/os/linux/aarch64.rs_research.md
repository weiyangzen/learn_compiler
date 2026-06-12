# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/aarch64.rs

## Purpose
This is the Linux AArch64 runtime detector. It prefers ELF auxv hardware capability bits and falls back to `/proc/cpuinfo`, then translates those signals into `std_detect` feature bits with LLVM-compatible dependency rules.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- Internal `AtHwcap` struct capturing normalized AArch64 capability flags.
- `impl From<auxvec::AuxVec> for AtHwcap`.
- `impl From<cpuinfo::CpuInfo> for AtHwcap`.
- `AtHwcap::cache(self) -> cache::Initializer`.

## Control Flow
`detect_features` first tries `auxvec::auxv()` and, if successful, converts the result to `AtHwcap` and then to a cache initializer. If auxv fails, it tries parsing `/proc/cpuinfo` into the same intermediate struct. `AtHwcap::cache` then applies dependency-aware rules: FP gates `fp16`, SIMD requires FP and compatible half-float support, crypto requires AES+PMULL+SHA1+SHA2, and SVE/dotprod/rdm are only enabled if SIMD is valid.

## Dependencies
- `super::{auxvec, cpuinfo}`.
- `crate::detect::{bit, cache, Feature}`.

## Integration Points
Linux `mod.rs` routes AArch64 builds here. The normalized `AtHwcap` type isolates platform input format from the common feature cache consumed by the public macros and `features()` iterator.

## Risks
- `/proc/cpuinfo` parsing has a known FIXME for 32-bit compatibility naming.
- Feature semantics intentionally compress multiple raw bits into composite capability decisions, so mismatches with kernel naming or LLVM behavior would be user-visible.
- If both auxv and file parsing fail, all runtime features are disabled.

## Test/Build Signals
The sibling Linux auxv module ships sample auxv fixtures, and `std_detect/tests/cpu-detection.rs` exercises the exported macro surface on AArch64-enabled platforms.
