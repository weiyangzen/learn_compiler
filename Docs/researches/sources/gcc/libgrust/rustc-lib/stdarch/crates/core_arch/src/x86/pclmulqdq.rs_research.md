# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/pclmulqdq.rs

## Purpose
This file implements the carry-less multiply intrinsic used for polynomial multiplication over GF(2), exposed as `_mm_clmulepi64_si128`.

## Important APIs/Data Structures
- `_mm_clmulepi64_si128(a, b, imm8) -> __m128i` is the only public API.
- The function operates on `__m128i` operands and chooses which 64-bit halves to multiply based on immediate bits 0 and 4.
- `pclmulqdq(a, round_key, imm8)` is the underlying LLVM binding.
- The shared `constify_imm8!` macro from `macros.rs` turns the immediate selector into a compile-time constant.

## Control Flow
- The public wrapper defines a local `call!` macro that invokes the LLVM intrinsic.
- `constify_imm8!` expands the `imm8` argument to a fixed immediate and dispatches into `call!`.
- The actual operation is entirely delegated to LLVM/x86 once the immediate is constified.

## Dependencies
- `crate::core_arch::x86::__m128i`.
- `crate::stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- Local x86 macro infrastructure from `macros.rs`.
- LLVM symbol `llvm.x86.pclmulqdq`.

## Integration Points
- Re-exported by `x86/mod.rs`.
- Depends on immediate-handling macro infrastructure shared across the x86 subtree.
- Linux and non-Linux codegen expectations differ in `assert_instr`, indicating assembler mnemonic differences across toolchains/platforms.

## Risks
- Correctness depends on callers supplying the intended immediate selector; only bits 0 and 4 matter semantically, but the full immediate goes through constification.
- The wrapper is target-feature gated and unsafe.
- Platform-specific instruction-name assertions mean build behavior can vary slightly across operating systems even when semantics match.

## Test/Build Signals
- `assert_instr` checks cover all immediate combinations, with OS-specific mnemonics on Linux.
- A `simd_test(enable = "pclmulqdq")` validates several known-good polynomial multiplication outputs from Intel documentation, including a high-bit edge case.
