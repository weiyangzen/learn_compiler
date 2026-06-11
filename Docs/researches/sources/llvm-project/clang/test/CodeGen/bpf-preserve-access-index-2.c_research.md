# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index-2.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index-2.c`
Purpose: negative test showing that plain address-taking through a macro `_(&arg->c[3].b)` does not trigger preserve-access-index intrinsics unless the builtin is used. Integration role: separates ordinary debug-info/codegen from explicit CO-RE relocation instrumentation. Risk/study note: absence of intrinsics is the assertion.
