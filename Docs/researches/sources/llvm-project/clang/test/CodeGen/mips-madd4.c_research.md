# Research: sources/llvm-project/clang/test/CodeGen/mips-madd4.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-madd4.c`
Purpose: tests instruction selection differences under `-mmadd4`/`-mno-madd4` and NaN-handling mode. Key symbols/config: `madd/msub/nmadd/nmsub` source shapes on float/double, checks for fused vs separate mul/add/sub assembly, and `-fno-honor-nans` gating negative fused forms; integration role is target feature/codegen pattern coverage; risk/study note is the non-NaN mode is required for negative fused patterns because of signed-zero/NaN semantics.
