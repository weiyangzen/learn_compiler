# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/x86/fma.rs

## Purpose
This file provides the x86 FMA intrinsic surface for 128-bit and 256-bit floating-point vectors, covering fused multiply-add, fused multiply-subtract, alternating add/subtract forms, and negated variants for both packed and scalar-lane operations.

## Important APIs/Data Structures
- Representative packed APIs: `_mm_fmadd_pd`, `_mm256_fmadd_ps`, `_mm_fmsub_pd`, `_mm256_fmsubadd_ps`, `_mm_fnmadd_ps`, `_mm256_fnmsub_pd`.
- Representative scalar-lane APIs: `_mm_fmadd_sd`, `_mm_fmadd_ss`, `_mm_fmsub_sd`, `_mm_fnmadd_ss`, `_mm_fnmsub_sd`.
- Shared vector types: `__m128`, `__m128d`, `__m256`, `__m256d`.
- `simd_fma` from `simd_llvm` is used for the straightforward fused multiply-add packed operations.
- Many other operations are bound explicitly to LLVM x86 FMA intrinsics through a large `extern "C"` block.

## Control Flow
- Most public functions are one-line wrappers.
- Basic packed add forms call `simd_fma(a, b, c)`.
- Scalar-lane and alternate-sign forms delegate to named LLVM intrinsic bindings such as `vfmaddsd`, `vfmsubaddps256`, `vfnmaddss`, and `vfnmsubpd256`.
- There is no Rust-side branching or lane manipulation beyond choosing the correct bound intrinsic.

## Dependencies
- `crate::core_arch::simd_llvm::simd_fma`.
- Shared x86 vector definitions from `crate::core_arch::x86::*`.
- A large set of LLVM x86 FMA symbols.
- `stdarch_test::{assert_instr, simd_test}`.

## Integration Points
- Re-exported through `x86/mod.rs`.
- Sits alongside the SSE/AVX vector type infrastructure and assumes those shared types are the canonical register representations.
- Codegen expectations vary slightly by form, for example `vfmsub213ps` is used in some `assert_instr` annotations instead of a generic mnemonic.

## Risks
- The API surface is broad, so accidental mismatch between wrapper naming and bound LLVM symbol is a key maintenance risk.
- Correctness depends almost entirely on LLVM intrinsic selection and exact vector type layout.
- Because the file covers many sign and lane-retention variants, regression risk is higher when editing than in smaller wrapper modules.

## Test/Build Signals
- The file has dense `assert_instr` coverage across the public surface.
- Runtime `simd_test(enable = "fma")` coverage is extensive and exercises nearly every family of wrappers with concrete expected results.
- Test breadth is a strong signal that this module is expected to be stable despite being mostly thin glue.
