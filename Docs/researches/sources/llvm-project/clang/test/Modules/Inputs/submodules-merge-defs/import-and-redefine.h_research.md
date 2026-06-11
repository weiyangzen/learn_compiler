# Research: sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/import-and-redefine.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/import-and-redefine.h`
Purpose: forces prior import via `empty.h`, then reparses `defs.h`. Dependencies: `empty.h`, `defs.h`. Role: reproduces “definition imported but not visible, then redefined textually” merge path. Risk: tests AST merge ordering, not API semantics.
