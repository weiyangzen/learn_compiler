# Research: sources/llvm-project/clang/test/CodeGen/stmtexpr-init.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stmtexpr-init.c`
Purpose: tests GNU statement expressions that create internal static storage during initialization. `T1` returns the address of a statement-local `static char _x`, while macro `ARRAY_PTR(...)` builds internal `static const struct sized_array` objects used in `T2`. Risk is mishandling lifetime/linkage of statement-expression statics or flexible-array-style constant layout.
