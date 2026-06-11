# Research: sources/llvm-project/clang/test/CodeGen/neon-aapcs-align.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/neon-aapcs-align.c`
Purpose: checks ABI-dependent alignment of NEON vector globals and stores on ARM. `gl_b` is an `int32x4_t`; under AAPCS the store must use `align 8`, while iOS/Android defaults expect `align 16`. Integration role is target ABI alignment policy for vector types; risk is ABI-incompatible alignment on NEON data.
