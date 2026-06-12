# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/tbm.rs

## Purpose
This module exposes AMD TBM (Trailing Bit Manipulation) operations as Rust intrinsics. Unlike many stdarch files, most of the exported functionality is implemented directly with scalar bit-twiddling identities instead of calling LLVM intrinsics.

## Important APIs/Data Structures
- Exported operations cover both 32-bit and 64-bit forms of `_blcfill`, `_blci`, `_blcic`, `_blcmsk`, `_blcs`, `_blsfill`, `_blsic`, `_t1mskc`, and `_tzmsk`.
- The APIs operate on plain `u32`/`u64` scalars, not vector types.
- There is a commented-out `bextr` implementation and matching LLVM declarations for `llvm.x86.tbm.bextri.u32/u64`, disabled because of an LLVM codegen failure.
- Each function documents the semantic transformation around least-significant zero or one bits and edge cases such as “no zero bit” or “no set bit.”

## Control Flow
- Every exported intrinsic is a single-expression wrapper around a bitwise identity using `wrapping_add` or `wrapping_sub`.
- Examples:
  - `_blcfill_u32(x)` computes `x & (x + 1)`.
  - `_blcic_u32(x)` computes `!x & (x + 1)`.
  - `_tzmsk_u32(x)` computes `!x & (x - 1)`.
- The 64-bit variants mirror the 32-bit logic exactly, but many are compiled out on 32-bit x86 with `#[cfg(not(target_arch = "x86"))]` because the target generates poor code there.
- There is no branching in the implementations; special cases are encoded by the wrapping arithmetic behavior itself.

## Dependencies
- Runtime dependencies are minimal: the module only needs `stdarch_test::assert_instr` under `#[cfg(test)]`.
- No crate-level SIMD imports are required because the operations are scalar.
- The disabled `extern "C"` block shows intended LLVM integration for `bextr`, but the active code path avoids it.

## Integration Points
- This file feeds the public x86/x86_64 TBM intrinsic namespace with scalar bit-manipulation helpers.
- Callers integrate through `#[target_feature(enable = "tbm")]` and ordinary integer values rather than vector registers.
- The module’s tests live locally and do not require the helper utilities from `x86/test.rs`, which reflects the scalar-only API shape.

## Risks
- The commented-out `bextr` support indicates the TBM surface is incomplete due to backend limitations.
- Several 64-bit exports are unavailable on `target_arch = "x86"` because of codegen concerns, so API availability differs by architecture.
- The functions are marked `unsafe` even though the bodies are pure arithmetic; the safety requirement is entirely about CPU feature availability, which can be easy for callers to overlook.
- Because the implementations are algebraic identities rather than backend intrinsics, any mismatch with the ISA definition would have to be caught by tests, not by LLVM lowering.

## Test/Build Signals
- The test module exercises every active intrinsic family for representative normal and edge cases.
- 64-bit tests are conditionally excluded on `x86`, matching the conditional export strategy.
- The `bextr` tests are commented out together with the implementation, which is a clear signal of an intentionally unsupported area rather than an accidental gap.
- `assert_instr` annotations request TBM instruction names such as `blcfill`, `blci`, `blsfill`, and `tzmsk`, providing codegen-level checks in test builds.
