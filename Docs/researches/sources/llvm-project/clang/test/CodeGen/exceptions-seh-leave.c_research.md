# Research: sources/llvm-project/clang/test/CodeGen/exceptions-seh-leave.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-leave.c`
Purpose: tests `__leave` semantics through `__except` and `__finally`, including nested mixed constructs. Symbols like `__leave_with___except*`, `__leave_with___finally*`, and nested cases validate jump targets and finally helper invocation; study note is `__leave` targets the enclosing `__try`, not inner handlers.
