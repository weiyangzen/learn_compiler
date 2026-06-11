# Research: sources/llvm-project/clang/test/SemaCXX/out-of-line-def-mismatch.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/out-of-line-def-mismatch.cpp`
Verifies out-of-line member definitions diagnose precise mismatches against declarations, especially namespace-qualified types and parameter kinds. `N2::N1::S2::func` overloads intentionally differ in namespace lookup, pointerness, and arity. Integration is declaration matching and note generation.
