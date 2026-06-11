# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f16c-builtins.c

Source group: `group-005066-cc595568ff22`
Grouped report: `Docs/researches/groups/group-005066-cc595568ff22_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f16c-builtins.c`
Purpose: covers half-to-float conversion builtins in AVX512 FP16 contexts, especially masked and mask-zero forms of `vcvtph2ps` and the round-control `_mm512_cvt_roundph_ps` family.

Important symbols/configuration: target features are `+avx512fp16 +avx512f +avx512vl`; the filename says `f16c`, but the active feature set is FP16-era AVX512. Checks focus on `cir.cast floating` from `!cir.f16` vectors to float vectors, `cir.vec.ternary` for masking, and `llvm.x86.avx512.mask.vcvtph2ps.512` for round-control variants.

Dependencies/integration role: uses `<immintrin.h>` plus raw builtins such as `__builtin_ia32_vcvtph2ps*_mask`; local typedefs `__v8hi`/`__v16hi` expose the header builtin ABI explicitly. It validates that CIR handles both pure vector casts and the intrinsic form used when explicit rounding control is requested.

Risks: file naming vs feature naming is easy to misread; mask-zero tests rely on zero-valued source vectors from `_mm*_setzero_ps()` rather than a dedicated zeroing intrinsic in CIR; round-mode tests assume `_MM_FROUND_NO_EXC` lowers to immediate `8`.

Study notes: this file cleanly separates two lowering styles. Plain masked conversions become `fpext + select`, while explicit round-control conversions stay as target intrinsics with passthrough vector, mask scalar, and rounding immediate.
