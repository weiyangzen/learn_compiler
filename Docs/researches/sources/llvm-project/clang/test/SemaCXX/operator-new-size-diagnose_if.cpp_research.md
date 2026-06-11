# Research: sources/llvm-project/clang/test/SemaCXX/operator-new-size-diagnose_if.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/operator-new-size-diagnose_if.cpp`
Checks `diagnose_if` on allocation function size parameters fires for exact element counts in scalar and array `new`. `T0::operator new` and `T1::operator new[]` are the interesting hooks. Integration is attribute-triggered diagnostics after `new` size computation.
