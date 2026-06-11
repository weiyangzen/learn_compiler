# Research: sources/llvm-project/clang/test/Sema/defer-ts.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/defer-ts.c`
Main semantic test for `_Defer` control-flow restrictions in C23. Functions `f1`-`f10` cover entering/exiting defer via `goto`, `return`, `break`, `continue`, and `switch` labels; integration role is defining the defer control-flow model. Risk is high wording brittleness because many cases rely on paired error/note diagnostics explaining whether a jump enters, exits, or bypasses a defer statement.
