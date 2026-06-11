# Research: sources/llvm-project/clang/lib/Headers/pconfigintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/pconfigintrin.h`
Purpose: x86 platform-configuration intrinsic wrapper for the `PCONFIG` instruction. Important symbols are the include-discipline guard (`x86intrin.h`/`immintrin.h` only), `__PCONFIG_KEY_PROGRAM`, `__DEFAULT_FN_ATTRS` targeting `"pconfig"`, and `_pconfig_u32`, which emits inline asm with `a/b/c/d` register operands and returns `eax`. Dependency-wise it requires GNU inline asm support via `__has_extension(gnu_asm)`. Risk/study note: the caller-owned `__d[]` array is both input and output register state, so misuse can silently corrupt expectations.
