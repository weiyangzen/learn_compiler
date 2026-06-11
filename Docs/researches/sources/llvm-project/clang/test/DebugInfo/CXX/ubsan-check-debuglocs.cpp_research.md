# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ubsan-check-debuglocs.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ubsan-check-debuglocs.cpp`
Ensures UBSan-generated null/type-mismatch handler calls retain `!dbg` locations. It is sanitizer instrumentation coverage, important because compiler-inserted checks often bypass normal source-location plumbing.
