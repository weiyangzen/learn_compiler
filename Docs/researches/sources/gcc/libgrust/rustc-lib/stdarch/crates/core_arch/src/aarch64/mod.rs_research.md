# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/aarch64/mod.rs

## Purpose
Defines the AArch64 intrinsic module surface by wiring together submodules, re-exporting them, and exposing a small local intrinsic wrapper for the `BRK` trap instruction.

## Important APIs/data structures
- Submodules and re-exports: `v8`, `neon`, `crypto`, `tme`, `crc`, `prefetch`, plus `super::acle`
- Local function `unsafe fn brk() -> !`
- Test-only `assert_instr` import and `test_support` module

## Control flow
The module body is mostly static structure: it declares each submodule and re-exports all of them. The only executable item is `brk()`, which is annotated for instruction assertion in tests and delegates to `crate::intrinsics::abort()` to model trap behavior.

## Dependencies
- Depends on sibling AArch64 submodules and on `crate::intrinsics::abort`.
- Test-only dependency on `stdarch_test::assert_instr`.

## Integration points
- This is the aggregation layer that shapes the public `aarch64` API of `core_arch`.
- The `brk` helper adds a locally defined intrinsic-like entry point alongside the imported submodules.

## Risks
- Re-export structure determines the visible module API, so misplaced additions or removals here can create silent surface-area regressions.
- `brk()` documents trap intent through an abort shim rather than exposing literal inline assembly.

## Test/build signals
- Build-time signal comes from successful module resolution and re-export wiring.
- `assert_instr(brk)` provides a codegen check for the trap wrapper during tests.
