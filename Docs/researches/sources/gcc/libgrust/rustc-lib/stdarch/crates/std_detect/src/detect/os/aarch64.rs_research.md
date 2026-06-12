# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/aarch64.rs

## Purpose
This backend implements direct AArch64 runtime probing by reading architectural feature registers with `mrs`. It is used on operating systems that let user space read the relevant EL1 ID registers safely.

## Important APIs/Data Structures
- `detect_features() -> cache::Initializer`: populates the shared feature bitset.
- `bits_shift(x, high, low) -> u64`: extracts register bitfields.
- `cache::Initializer`: mutable bitset sink for discovered features.

## Control Flow
`detect_features` reads `ID_AA64ISAR0_EL1`, `ID_AA64PFR0_EL1`, and `ID_AA64ISAR1_EL1` via `llvm_asm!`. It derives booleans for AES, PMULL, SHA, atomics, FP, SIMD, SVE, and related extensions from register subfields, then sets corresponding `Feature` bits in the initializer. Composite features such as `crypto` and `asimd` intentionally encode LLVM-style dependency logic instead of blindly mirroring raw bits.

## Dependencies
- `crate::detect::{cache, Feature}`.
- `llvm_asm!`, enabled from the crate root on supported FreeBSD AArch64 builds.

## Integration Points
FreeBSD AArch64 re-exports this implementation, and any OS backend that guarantees `mrs` trapping behavior could do the same. The returned initializer feeds the shared `detect::cache` path consumed by `check_for`.

## Risks
- Running on an OS that does not trap or virtualize these register reads causes `SIGILL`.
- Composite feature rules assume LLVM semantics; divergence from compiler expectations would create mismatch between detection and generated code paths.
- `llvm_asm!` is legacy and target-specific.

## Test/Build Signals
The module comments explicitly tie support to FreeBSD/Linux versions that emulate the register access contract. FreeBSD’s dedicated test module dumps all detected AArch64 features through the public macros.
