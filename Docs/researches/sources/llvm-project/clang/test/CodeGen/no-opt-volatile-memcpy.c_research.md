# Research: sources/llvm-project/clang/test/CodeGen/no-opt-volatile-memcpy.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-opt-volatile-memcpy.c`
Purpose: validates that struct assignments involving `volatile` members are emitted as volatile `llvm.memcpy` calls and not optimized away.  
Important symbols/configuration: `struct s` with `volatile int x`, globals `gs` and `s`, functions `foo` and `fee`; checks `i1 true` volatile flag on memcpy.  
Dependencies/integration: depends on aggregate assignment lowering respecting volatility transitively through containing structs.  
Risks/study notes: self-assignment cases (`ls = ls`, `gs = gs`, `s = s`) are deliberate; this guards against “obviously dead” transformations that would violate volatile semantics.
