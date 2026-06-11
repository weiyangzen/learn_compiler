# Research: sources/llvm-project/clang/test/PCH/decl-in-prototype.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/decl-in-prototype.c`
Purpose: ensures an enum declared in a function prototype is serialized somehow and later usable from imported inline function `f`. Important symbol is `static inline int f(enum { x, y } p) { return y; }`. Dependencies/integration: local enum declarations inside parameter lists. Risk/study note: prototype-scoped decls are unusual and easy to miss in serialization.
