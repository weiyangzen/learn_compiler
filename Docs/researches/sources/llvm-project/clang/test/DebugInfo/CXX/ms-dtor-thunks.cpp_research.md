# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-dtor-thunks.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-dtor-thunks.cpp`
Ensures MS ABI scalar deleting destructor thunks for `S`, `T`, and `U` call the real destructors with attached debug locations. It integrates class hierarchy lowering, exported ABI entrypoints, and line-table-only debug info; risk is anonymous/unattributed thunk bodies.
