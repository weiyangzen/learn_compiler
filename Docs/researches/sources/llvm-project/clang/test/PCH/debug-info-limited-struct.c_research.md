# Research: sources/llvm-project/clang/test/PCH/debug-info-limited-struct.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/debug-info-limited-struct.c`
Purpose: ensures a struct imported from PCH still gets a full debug type, not just a forward declaration, under `-debug-info-kind=limited`. Dependencies/integration: DWARF type emission from imported ASTs. Risk/study note: debug info quality can silently regress without affecting codegen.
