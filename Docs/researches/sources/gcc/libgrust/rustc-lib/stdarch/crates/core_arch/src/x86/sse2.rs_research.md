# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/sse2.rs

## Purpose
This file implements the Rust `core_arch` SSE2 intrinsic surface for x86/x86_64. It is the largest of the three modules in this work item and acts as a foundational SIMD binding layer for integer 128-bit vector operations, double-precision floating-point operations, memory movement, comparisons, conversions, shuffles, and cache/fence instructions. Its role is not to provide higher-level algorithms, but to expose stable Rust intrinsics that map closely to Intel SSE2 semantics while fitting Rust’s type system and compile-time constant requirements.

## Important APIs and Data Structures
- Public API shape: a large set of `pub unsafe fn` intrinsics named after Intel conventions such as `_mm_add_epi8`, `_mm_slli_si128`, `_mm_loadu_si128`, `_mm_cmpge_pd`, and `_mm_cvttpd_epi32`.
- Core vector types come from `crate::core_arch::x86::*`, especially `__m128i`, `__m128d`, and `__m128`, with lane reinterpretation helpers like `as_i8x16`, `as_i16x8`, `as_i32x4`, `as_i64x2`, `as_u8x16`, and `as_u16x8`.
- Internal SIMD lane types from `simd::*` and `simd_llvm::*` are the working representation for arithmetic and shuffles, such as `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, and helpers like `simd_add`, `simd_saturating_add`, `simd_shuffle2`, `simd_shuffle4`, `simd_shuffle8`, `simd_shuffle16`, `simd_insert`, `simd_extract`, and `simd_cast`.
- LLVM-backed extern intrinsics are declared in a large `extern "C"` block with `#[link_name = "..."]` bindings for instructions that cannot be expressed directly or efficiently via generic SIMD operations, such as `pavgb`, `pmaddwd`, `pslliw`, `cmpsd`, `storeudq`, and `maskmovdqu`.
- Memory and platform support APIs include `ptr::read_unaligned`, `ptr::copy_nonoverlapping`, and `intrinsics::nontemporal_store`.

## Control Flow
The dominant pattern is thin wrapper functions that:
1. Require the feature with `#[target_feature(enable = "sse2")]`.
2. Convert `__m128*` inputs into lane-typed vectors.
3. Dispatch to one of three implementation styles:
   - generic SIMD operations like `simd_add` or `simd_mul`,
   - hand-built lane shuffles with `simd_shuffle*`,
   - LLVM intrinsics declared in the local `extern "C"` block.
4. Repackage results with `transmute` or direct return.

Immediate-operand intrinsics use compile-time dispatch macros such as `constify_imm8!` and `constify_imm3!` so Rust can satisfy LLVM’s constant-immediate requirement. Two notable helper implementations, `_mm_slli_si128_impl` and `_mm_srli_si128_impl`, convert byte-shift immediates into explicit `match` arms that each call `simd_shuffle16` with constant selectors; out-of-range immediates fall back to the all-zero case by shifting against a zero vector.

Scalar-lane-preserving floating-point intrinsics such as `_mm_add_sd`, `_mm_div_sd`, `_mm_mul_sd`, and `_mm_sub_sd` compute only the low lane and rebuild the result with `simd_insert`, preserving the upper lane from the left operand. Comparison families follow the same “low-lane operation plus lane restoration” pattern for scalar forms, while packed forms delegate directly to vector comparison logic or LLVM compare intrinsics.

Load/store control flow splits along alignment and width:
- aligned loads/stores use direct pointer dereference or typed copy paths,
- unaligned forms use `ptr::copy_nonoverlapping`, `ptr::read_unaligned`, or LLVM `storeu.*` intrinsics,
- streaming stores use `intrinsics::nontemporal_store`,
- masked stores use `maskmovdqu`.

## Dependencies
- `crate::core_arch::{simd::*, simd_llvm::*, x86::*}` provides vector types, shuffle helpers, lane conversion helpers, and generic SIMD operators.
- `crate::intrinsics` is used for nontemporal stores.
- `crate::mem::{self, transmute}` is used heavily for representation changes and some test support.
- `crate::ptr` supports raw-pointer memory operations for unaligned and partial loads/stores.
- Under `#[cfg(test)]`, the file depends on `stdarch_test::{assert_instr, simd_test}` plus standard library test helpers like `black_box`, floating-point constants, boxed allocations, and transmute support.

## Integration Points
- This module is part of the `stdarch`-style `core_arch` x86 backend and exports stable intrinsics for downstream Rust code using `std::arch::x86`/`x86_64`.
- It establishes base functionality used conceptually by higher ISA modules; for example, later x86 feature modules rely on the same `__m128*` types, immediate-constification style, and LLVM binding patterns.
- The test module integrates with the project’s SIMD test harness through `#[simd_test(enable = "sse2")]`, which signals that callers and CI must run these tests only on hardware or emulation exposing SSE2.
- `assert_instr` annotations integrate with codegen validation by checking expected instruction selection, sometimes with platform caveats such as `not(target_os = "windows")`.

## Risks
- Almost every API is `unsafe`, so misuse of alignment, pointer validity, feature gating, or lane interpretation can cause undefined behavior or hardware faults.
- `transmute` is pervasive. The implementation relies on exact representation compatibility between wrapper types and lane vectors; any mismatch in surrounding type definitions would be catastrophic.
- Immediate-restricted intrinsics depend on `constify_imm*` and manual `match` tables. Bugs there would silently produce wrong shuffles or lane selection rather than obvious compile failures.
- Memory intrinsics have distinct alignment and non-temporal semantics. Accidentally calling aligned variants on unaligned pointers or misunderstanding cache behavior is a realistic integration hazard.
- Floating-point compare and conversion semantics are subtle, especially with NaN handling and truncation versus rounding variants; the module mirrors hardware behavior, which may surprise higher-level callers.
- Several `assert_instr` checks are conditional or relaxed because LLVM may choose alternate instruction domains. That means codegen expectations are partly backend-sensitive.

## Test/Build Signals
- The file includes an extensive `#[cfg(test)] mod tests` spanning arithmetic, saturation, shifting, bitwise ops, comparisons, conversions, constructors, loads/stores, shuffles, casts, and double-precision operations. The test volume indicates this file is a mature and heavily exercised binding layer.
- Many tests target edge cases, especially overflow/saturation behavior, NaN-sensitive compare families, immediate-controlled shuffles, and memory movement variants.
- Instruction-selection expectations are encoded through `#[cfg_attr(test, assert_instr(...))]`, which acts as a build-time codegen signal in addition to runtime functional testing.
- The presence of platform-conditional instruction assertions suggests known backend variance across targets and toolchains; successful builds depend both on Rust-side correctness and LLVM lowering behavior.
