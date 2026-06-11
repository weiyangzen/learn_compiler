# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx2-builtins.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx2-builtins.c`
Purpose: partial AVX2 builtin coverage, mostly shuffle/blend lowering plus a few arithmetic/bit-manipulation forms.

Important symbols/configuration: `+avx2`, freestanding, both C/C++; functions include `_mm256_inserti128_si256`, `_mm256_blend_epi16`, `_mm_blend_epi32`, `_mm256_blend_epi32`, `_mm256_shufflelo/hi_epi16`, `_mm256_mul_epu32`, `_mm256_mul_epi32`, and `_mm256_alignr_epi8`. CIR uses shuffles, bitcasts, vector splats, bitwise `and`, shifts, and multiply rather than target intrinsics for many cases.

Dependencies/integration role: depends on `<immintrin.h>` and intentionally mirrors only part of upstream x86 builtin coverage. It demonstrates CIR canonicalization of several AVX2 wrappers into target-independent vector IR.

Risks/study notes: comments again note incomplete parity with Clang’s full test suite. Arithmetic cases like `_mm256_mul_epi32` are useful study material because they reveal how signed 32-bit lanes are widened and normalized before multiplication.
