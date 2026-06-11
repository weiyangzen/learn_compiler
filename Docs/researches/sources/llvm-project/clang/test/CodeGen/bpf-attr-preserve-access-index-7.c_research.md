# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-7.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-7.c`
Purpose: verifies that forward declarations carrying `__reloc__` are enough for later definitions to participate in preserve-access-index lowering. `struct __reloc__ s1;` etc. plus later plain definitions still yield full preserve intrinsic chains. Integration role: covers attribute attachment via forward decls rather than definition-site spelling. Risk/study note: important for real headers where attributes may appear on declarations only.
