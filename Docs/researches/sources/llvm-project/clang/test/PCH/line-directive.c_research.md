# Research: sources/llvm-project/clang/test/PCH/line-directive.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/line-directive.c`
Purpose: tests that an imported declaration with `#line` remapping still reports redefinition notes at the remapped source location. Important symbol is `double x;` conflicting with header `int x;`. Dependencies/integration: diagnostics/source locations from PCH. Risk/study note: grep-based line check keeps it focused on location, not full message text.
