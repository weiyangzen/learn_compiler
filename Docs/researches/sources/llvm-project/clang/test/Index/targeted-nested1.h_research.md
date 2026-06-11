# Research: sources/llvm-project/clang/test/Index/targeted-nested1.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/targeted-nested1.h`
Purpose: minimal nested header contributing `extern int NestedVar1;`. Integration role: included by `targeted-top.h` and used by targeted annotation/cursor/file-ref tests to verify selective deserialization across include depth. No internal risks beyond being context-only.
