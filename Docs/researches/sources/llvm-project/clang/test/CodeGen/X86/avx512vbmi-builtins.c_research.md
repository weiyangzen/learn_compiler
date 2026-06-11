# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi-builtins.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vbmi-builtins.c`
- Purpose: CodeGen and `constexpr` tests for AVX-512 VBMI byte-oriented permutation and multishift intrinsics at 512-bit width.
- Configuration: `+avx512vbmi` only; tested across C/C++, 32/64-bit Darwin, and both old/new constant interpreters.
- Important symbols: `_mm512_permutex2var_epi8`, `_mask_`, `_maskz_`, `_mask2_` variants; `_mm512_permutexvar_epi8`; `_mm512_multishift_epi64_epi8` and masked forms. Expected LLVM intrinsics are `@llvm.x86.avx512.vpermi2var.qi.512`, `@llvm.x86.avx512.permvar.qi.512`, and `@llvm.x86.avx512.pmultishift.qb.512`.
- Dependencies: `<immintrin.h>` plus helper macros like `match_v64qu`.
- Integration role: regression coverage for Clang’s lowering of byte-lane permutation/multishift builtins and for constant folding of their byte-selection semantics.
- Risks: no coverage for 128/256-bit VL forms here; only positive cases are checked. `_mask2_` is easy to misread because the merge source differs from `_mask_`, so future edits are error-prone.
- Study notes: the constexpr vectors are intentionally patterned to make source-selection obvious: indices below/above 64 distinguish `A` vs `B`, alternating masks show merge/zero behavior, and multishift tests use repeated shift-control bytes to make extracted nibbles visually predictable.
