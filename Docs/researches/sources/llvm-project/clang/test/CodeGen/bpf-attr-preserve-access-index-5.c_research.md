# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-5.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-5.c`
Purpose: partial propagation case where the inner record `s1`, the union field in `s2`, and outer `s3` are attributed, but `s2` itself is not. Expected IR preserves outer `s3`, skips a struct preserve for `s2`, preserves the attributed union, then preserves array and inner struct access. Integration role: clarifies that field attributes can re-enable preservation even if the containing record lacks it. Risk/study note: distinguishes record attributes from field attributes.
