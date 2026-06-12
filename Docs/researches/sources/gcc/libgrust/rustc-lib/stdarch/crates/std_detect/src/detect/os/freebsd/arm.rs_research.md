# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/freebsd/arm.rs

## Purpose
This module provides FreeBSD ARM runtime feature detection by decoding ELF auxiliary-vector hardware capability bits.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`.
- `auxvec::auxv() -> Result<AuxVec, ()>`.
- `AuxVec { hwcap, hwcap2 }` from the sibling parser.

## Control Flow
The function creates an empty cache initializer, defines a helper closure that sets a feature bit when a predicate is true, then calls `auxvec::auxv()`. On success it maps `hwcap` bit `0x00001000` to `Feature::neon` and `hwcap2` bit `0x00000002` to `Feature::pmull`. On auxv failure it returns an all-disabled initializer.

## Dependencies
- `super::auxvec`.
- `crate::detect::{cache, Feature}`.

## Integration Points
`detect/os/freebsd/mod.rs` routes ARM targets here. The cache initializer feeds the common detection cache used by the architecture macro layer.

## Risks
- Only two features are recognized, so FreeBSD ARM coverage is intentionally narrower than Linux AArch64.
- Returning zeroed capabilities on parse failure may hide environment issues but preserves safety.

## Test/Build Signals
There are no local assertions in this file; verification relies on the shared auxv parser and higher-level detection tests that call ARM feature macros.
