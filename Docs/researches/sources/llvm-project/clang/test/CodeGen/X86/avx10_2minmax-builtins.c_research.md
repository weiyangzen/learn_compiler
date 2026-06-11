# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2minmax-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2minmax-builtins.c`
- Purpose: CodeGen coverage for the AVX10.2 `minmax` builtin family across BF16, FP16, FP32, FP64, and scalar low-lane forms with optional rounding control.
- Important symbols: `_mm*_minmax_pbh/pd/ph/ps`, `_mm*_mask*_minmax_*`, scalar `_mm_minmax_sd/sh/ss` and `_round_*` variants. Checked intrinsics include `@llvm.x86.avx10.vminmaxbf16*` and `@llvm.x86.avx10.mask.vminmax{pd,ph,ps,sd,sh,ss}*`.
- Configuration/deps: same `clang_cc1` AVX10.2 freestanding setup for `x86_64` and `i386`; depends on `<immintrin.h>`. All tests pass immediate control `127`; round forms pass `_MM_FROUND_NO_EXC`.
- Integration role: ensures Clang’s AVX10.2 headers wire the full type/width matrix to the corresponding LLVM intrinsics, including scalar-rounding entry points.
- Risks: some masked cases verify `select`/zeroing explicitly, but many only check that the right intrinsic is called. The meaning of the control immediate `127` is not validated here, only its acceptability and lowering path.
- Study notes: scalar `sd`/`sh`/`ss` forms still use vector-typed operands/results, matching Intel scalar-lane semantics where upper lanes are preserved or merged through the builtin wrapper.
