# Research: sources/llvm-project/clang/test/CodeGen/statements.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/statements.c`
Purpose: codegen smoke test for statement-related corner cases accepted under downgraded diagnostics. It covers mismatched `return` statements, multiple labels, label-address constants in static initializers, computed `goto`, and indirect `goto *b` with a `void *` label table. Risk is IR generation around GNU labels-as-values and tolerated semantic errors.
