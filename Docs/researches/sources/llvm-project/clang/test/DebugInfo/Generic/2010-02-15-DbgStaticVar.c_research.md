# Research: sources/llvm-project/clang/test/DebugInfo/Generic/2010-02-15-DbgStaticVar.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/2010-02-15-DbgStaticVar.c`
Checks a function-local `static` variable `b` has intentionally empty linkage name metadata. This is relevant because static locals are globally allocated but should not pretend to have a user-visible external linkage name.
