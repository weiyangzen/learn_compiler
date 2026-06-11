# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-3.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-3.c`
Purpose: chained-record test where all records carry the attribute. `__s3 -> a -> b[2].c` should emit preserve intrinsics at every struct/union/array step. Integration role: shows full recursive propagation when every named type is relocatable. Risk/study note: useful as the “all attributed” baseline for the next variants.
