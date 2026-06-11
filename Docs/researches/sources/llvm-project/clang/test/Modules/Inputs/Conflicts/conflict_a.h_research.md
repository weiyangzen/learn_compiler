# Research: sources/llvm-project/clang/test/Modules/Inputs/Conflicts/conflict_a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/Conflicts/conflict_a.h`
Defines global `int conflict_a;`; used as a simple conflicting declaration/definition payload. Risk/study: global definition, not declaration, matters for ODR/module conflict tests.
