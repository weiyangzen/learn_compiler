# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512ifma-builtins.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512ifma-builtins.c`
- Purpose: CodeGen and `constexpr` regression test for AVX-512 IFMA 512-bit integer fused multiply-add intrinsics on 52-bit limbs.
- Configuration: `clang_cc1` runs in C and C++, on `x86_64` and `i386` Darwin triples, with `+avx512ifma`; each run is duplicated with `-fexperimental-new-constant-interpreter`.
- Important symbols: wrappers for `_mm512_madd52hi_epu64`, `_mm512_madd52lo_epu64`, plus `_mask_` and `_maskz_` forms. `CHECK` lines require lowering to `@llvm.x86.avx512.vpmadd52h.uq.512` / `...vpmadd52l.uq.512` and mask handling via `select`.
- Dependencies: `<immintrin.h>` supplies the intrinsics and vector types; `builtin_test_helpers.h` supplies `TEST_CONSTEXPR` and match helpers such as `match_v8di`.
- Integration role: validates both header surface and Clang builtin lowering for 512-bit IFMA, and separately validates compile-time interpreter semantics for lane-wise arithmetic and masking.
- Risks: test coverage is value-specific and only exercises a few masks (`0x00`, `0xFF`) and edge operands around `0xFFFFFFFFFFFFF`; it assumes helper macros correctly detect vector equality. No negative tests for missing target features or non-constant immediates because these intrinsics do not use immediates.
- Study notes: `madd52hi` cases focus on upper 52-bit contribution behavior, while `madd52lo` cases focus on low-part accumulation and wrap-style edge cases. The constant-eval checks are as important as the IR checks here.
