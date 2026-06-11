# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vbmi2-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vbmi2-builtins.c`
Purpose: exercises AVX512VBMI2 shift-double builtins (`shldi/shrdi/shldv/shrdv`) for 16/32/64-bit lanes, including masked and mask-zero forms.

Important symbols/configuration: target feature is `+avx512vbmi2`; runs cover CIR, LLVM IR, and legacy IR. The central lowering is funnel-shift intrinsics `fshl`/`fshr`, with immediate shifts represented as splats and masked variants implemented with `cir.vec.ternary`.

Dependencies/integration role: depends on `<immintrin.h>` and LLVM generic funnel-shift intrinsics rather than x86-named intrinsics. CIR often bitcasts between `<8 x i64>` storage-shaped vectors and lane-accurate `<16 x i32>` / `<32 x i16>` views, showing how the frontend header ABI and operation width are reconciled.

Risks: many checks validate only presence of `fshl/fshr` and select, so operand-order regressions could slip through if FileCheck is too loose; variable-shift forms depend on helper wrapper calls like `_mm512_shldv_epi16`, making tests sensitive to whether those helpers remain explicit calls in CIR.

Study notes: this file is a compact reference for immediate-vs-variable rotate/shift-double lowering. Immediate forms go directly to `fshl/fshr` with splat constants; variable forms call helper wrappers or directly lower to vector funnel shifts, then apply mask selects.
