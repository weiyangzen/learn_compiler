# Research: sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-merged.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/cxx-decls-merged.h`
Companion header re-declaring many entities from `cxx-decls-imported.h` plus globals/instances. Role is cross-module merge consistency. Risk/study: matching layout/linkage is critical.
