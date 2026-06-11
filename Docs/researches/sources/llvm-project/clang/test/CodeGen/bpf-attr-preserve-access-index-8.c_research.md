# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-8.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-8.c`
Purpose: similar to file 7, but with plain forward declarations and attributes only on later definitions. Expected result is still full preservation through `s3 -> s2 -> union -> array -> s1`. Integration role: confirms definition-site attributes suffice without attributed forward decls. Risk/study note: together with file 7, it brackets both declaration-order patterns.
