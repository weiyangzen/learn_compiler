# Research: sources/llvm-project/clang/test/Index/asm-attribute.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/asm-attribute.c`
Tiny test that a function with `__asm__("_foo_")` exposes both the `FunctionDecl` and the asm label cursor/range. Integration role is attribute surface coverage for assembler labels.
