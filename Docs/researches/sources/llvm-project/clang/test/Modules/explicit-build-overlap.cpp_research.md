# Research: sources/llvm-project/clang/test/Modules/explicit-build-overlap.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-overlap.cpp`
Purpose: verifies explicit build works when modules overlap transitively and decluse remains satisfied regardless of build order (`a` then `b`, or `b` then `a`). Role: overlapping explicit-PCMs regression. Risk: no local diagnostics expected.
