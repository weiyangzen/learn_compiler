# Research: sources/llvm-project/clang/test/CodeGen/merge-statics.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/merge-statics.c`
Purpose: verifies two declarations/definitions of the same static object become one LLVM global. Key symbols/config: `static struct s a;`, pointer initializer `ap1 = &a`, later definition with initializer, and single expected `@a`; integration role is global merging correctness coverage; study note is source order matters because the address is taken before the full definition appears.
