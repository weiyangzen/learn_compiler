# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/freebsd/powerpc.rs

## Purpose
This FreeBSD PowerPC detector extracts Altivec, VSX, and POWER8 capability bits from the FreeBSD aux vector.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- `auxvec::AuxVec` input with `hwcap` and `hwcap2`.
- `Feature::{altivec, vsx, power8}`.

## Control Flow
The function builds an empty initializer, then reads the aux vector. On success it tests `hwcap & 0x10000000` for Altivec, `hwcap & 0x00000080` for VSX, and `hwcap2 & 0x80000000` for POWER8, setting each feature bit that is present. On failure it returns the default initializer.

## Dependencies
- `super::auxvec`.
- `crate::detect::{cache, Feature}`.

## Integration Points
This module is selected by `detect/os/freebsd/mod.rs` for `powerpc64` builds and feeds the common runtime cache used by feature-detection macros.

## Risks
- The code assumes FreeBSD uses the same capability masks as Linux for these particular PowerPC features.
- Only three features are surfaced, so richer ISA distinctions are not modeled here.

## Test/Build Signals
There are no local tests; confidence comes from the shared auxv parser and parity with the Linux PowerPC detector logic.
