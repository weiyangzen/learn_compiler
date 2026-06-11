# Research: sources/llvm-project/clang/test/CodeGen/x86-hreset-intrin.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/x86-hreset-intrin.c`
Intrinsic mapping test for `_hreset` from `<immintrin.h>`, expecting inline asm with the `hreset` mnemonic and `ax` constraint. Integration role is builtin-to-IR lowering for a target feature-gated x86 instruction.
