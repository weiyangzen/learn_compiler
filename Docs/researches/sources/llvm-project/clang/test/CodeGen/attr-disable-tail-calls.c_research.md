# Research: sources/llvm-project/clang/test/CodeGen/attr-disable-tail-calls.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-disable-tail-calls.c`
Purpose: checks how `disable_tail_calls` reaches LLVM IR, and how the global driver flag `-fno-optimize-sibling-calls` affects ordinary functions. Key symbols are `f1`, `f2`, and the `DISABLE`/`ENABLE` `FileCheck` prefixes that compare attribute groups for `"disable-tail-calls"="true"` vs omission of `"false"`. Integration is direct `clang_cc1 -emit-llvm` IRGen testing on macOS x86_64; risk is brittle dependence on attribute emission policy, especially the expectation that `"false"` is not materialized.
