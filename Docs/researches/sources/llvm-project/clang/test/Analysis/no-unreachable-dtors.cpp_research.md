# Research: sources/llvm-project/clang/test/Analysis/no-unreachable-dtors.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/no-unreachable-dtors.cpp`
Purpose: debug-stats check that a trailing `return` does not create unreachable CFG blocks solely for destructors. Important symbol is local `S s;`; integration role is CFG-quality metrics, asserted through `debug.Stats` output.
