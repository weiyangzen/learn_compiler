# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512convert-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512convert-builtins.c`
- Purpose: codegen test for AVX10.2 conversion builtins involving FP16, BF8, and HF8 packed formats.
- Configuration: `+avx10.2`, both 64-bit and 32-bit, LLVM IR checks only.
- Important symbols: `_mm512_cvtx2ps_ph` and rounded/masked variants, bias/saturating conversion families between FP16 and BF8/HF8, paired 2xFP16-to-8-bit packers, and reverse conversions like `_mm512_cvthf8_ph`, `_mm512_cvtph_bf8`, `_mm512_cvtbf8_ph`.
- Dependencies: `<immintrin.h>`, AVX10 intrinsics such as `llvm.x86.avx10.mask.vcvt2ps2phx.512`, `vcvtbiasph2bf8*`, `vcvtph2hf8*`; some fallback-style lowering uses sign-extension plus `llvm.x86.avx512.pslli.w.512`.
- Integration role: validates that Clang picks the right target intrinsic family and applies mask/zero-mask semantics correctly for newly introduced low-precision interchange formats.
- Risks/study notes: watch mask widths carefully (`__mmask32` vs `__mmask64`); this file also shows that some conversions are direct target intrinsics while others are synthesized from simpler IR operations.
