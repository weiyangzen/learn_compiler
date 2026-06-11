# Research: sources/llvm-project/clang/test/CodeGen/attribute_constructor.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attribute_constructor.c`
Purpose: smoke test that `__attribute__((constructor))` causes emission into `llvm.global_ctors`. Symbols are `foo` and external `bar`. Integration is constructor registration rather than function-body semantics.
