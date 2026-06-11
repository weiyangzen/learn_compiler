# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512satcvtds-builtins.c`
- Purpose: CodeGen coverage for AVX10.2 512-bit truncating saturating conversions from `__m512d`/`__m512` to signed and unsigned 32-bit integer vectors, including masked, zero-masked, and explicit-rounding entry points.
- Important symbols: `_mm512_cvtts_pd_epi32`, `_mm512_cvtts_pd_epu32`, `_mm512_cvtts_ps_epi32`, `_mm512_cvtts_ps_epu32`, plus `_mask`, `_maskz`, and `_round*` forms. Checked LLVM intrinsics are `@llvm.x86.avx10.mask.vcvttpd2dqs.round.512`, `...vcvttpd2udqs.round.512`, `...vcvttps2dqs.round.512`, and `...vcvttps2udqs.round.512`.
- Configuration/deps: `clang_cc1`, `-ffreestanding`, `-flax-vector-conversions=none`, `-target-feature +avx10.2`, both `i386` and `x86_64`; depends on `<immintrin.h>` and vector typedefs there.
- Integration role: verifies Clang header builtins and semantic builtin lowering for the 512-bit AVX10.2 saturating/truncating convert family on both 32-bit and 64-bit x86 frontends.
- Risks: checks mostly assert intrinsic selection, not exact mask merge/zeroing IR shape or rounding immediate encoding; trailing `X64`/`X86` checks are placeholders and add no real ABI-specific validation.
- Study notes: both “plain” and `_round*` forms intentionally converge on the same `.round.512` LLVM intrinsics, with `_MM_FROUND_NO_EXC` carrying the explicit rounding-control path.
