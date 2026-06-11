# Research: sources/llvm-project/clang/test/Tooling/auto-detect-from-source.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/auto-detect-from-source.cpp`
Purpose: tests command inference from the exact source file and then from a sibling file copied under another name. The macro `SECRET` becomes `XYZZY` only if the compile command is discovered or inferred correctly. Study note: this is about source-driven command lookup, not parsing.
