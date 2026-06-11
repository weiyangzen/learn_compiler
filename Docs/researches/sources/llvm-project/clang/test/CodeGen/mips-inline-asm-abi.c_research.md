# Research: sources/llvm-project/clang/test/CodeGen/mips-inline-asm-abi.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-inline-asm-abi.c`
Purpose: checks that including top-level inline asm does not disturb the object ABI flag. Key symbols/config: emitted object header read by `llvm-readobj` and expected `EF_MIPS_ABI_O32`; integration role is object-generation/ABI-flag regression coverage; study note is the source code itself is trivial because the bug surface is object metadata.
