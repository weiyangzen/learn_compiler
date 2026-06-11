# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-6.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-6.c`
Purpose: positive case where both outer and inner records plus the union field are attributed. The chain `arg->a.b[2].c` should preserve at every layer. Integration role: complements files 3–5 by showing maximal propagation with mixed record/field annotations. Risk/study note: effectively the fully explicit form.
