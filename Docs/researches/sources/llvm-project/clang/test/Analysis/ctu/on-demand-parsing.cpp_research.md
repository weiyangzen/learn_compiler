# Research: sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.cpp`
Linux-only C++ on-demand CTU counterpart to `ctu/main.cpp`. It loads `Inputs/other.cpp` and `Inputs/chain.cpp` from source via invocation metadata and verifies the same imported functions, namespace/class members, virtual dispatch, chain calls, and macro diagnostics.
