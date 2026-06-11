# Research: sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/C_one.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/wildcard-submodule-exports/C_one.h`
Purpose: imports `A.One` and `B.One`, then declares `long *C1;`. Role: consumer that should see wildcard-exported submodules transitively. Risk: import graph is the real subject.
