# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512minmax-builtins.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512minmax-builtins.c`
- Purpose: lowering test for AVX10.2 `minmax` builtins across BF16, FP16, FP32, and FP64 512-bit forms.
- Configuration: `+avx10.2`, both x86_64 and i386, with immediate control byte `127` and explicit round-mode variants using `_MM_FROUND_NO_EXC`.
- Important symbols: `_mm512_minmax_*`, `_mm512_mask_minmax_*`, `_mm512_maskz_minmax_*`, and `_round_` variants; BF16 uses `llvm.x86.avx10.vminmaxbf16512`, while FP types use `llvm.x86.avx10.mask.vminmax{pd,ph,ps}.round`.
- Dependencies: `<immintrin.h>`, mask types matching vector width.
- Integration role: exercises the immediate-controlled min/max selection API and confirms masked and rounded forms share the expected backend intrinsic family.
- Risks/study notes: immediate `127` is only a placeholder here; semantic decoding of control bits is not tested, only frontend acceptance and intrinsic routing.
