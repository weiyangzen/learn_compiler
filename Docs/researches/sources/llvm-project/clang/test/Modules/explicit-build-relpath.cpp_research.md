# Research: sources/llvm-project/clang/test/Modules/explicit-build-relpath.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-relpath.cpp`
Purpose: tests mixing relative and absolute `-fmodule-file=` paths, and detects duplicate definitions when two PCMs for the same logical module are loaded. Role: path canonicalization and duplicate-module detection regression. Risk: filesystem location is part of module identity handling.
