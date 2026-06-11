# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-1.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-1.c`
Purpose: tests `__attribute__((preserve_access_index))` on a struct with an anonymous union and nonzero-stride array access. `test` should emit `llvm.preserve.struct.access.index`, `array.access.index`, and `union.access.index` in the expected chain for `arg->a + arg[1].b`. Integration role: validates CO-RE relocation metadata insertion for basic member/array/union traversal. Risk/study note: the attribute is on the record type, not on individual expressions.
