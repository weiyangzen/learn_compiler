# Research: sources/llvm-project/clang/test/Analysis/ctu/test-import-failure.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/test-import-failure.cpp`
Crash-resilience test for CTU import failure caused by intentionally incompatible imported definitions around `std::__get_first_arg`. It depends on an external imported AST and checks that Clang emits incompatibility/import-failure warnings instead of crashing.
