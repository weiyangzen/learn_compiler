# Research: sources/llvm-project/clang/test/SemaCXX/pragma-visibility.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pragma-visibility.cpp`
Tests balancing and scope rules for `#pragma GCC visibility push/pop`, especially around namespaces with visibility attributes and template declarations. It also verifies these pragmas are allowed in class/function scope syntactically. Integration is visibility-stack bookkeeping and diagnostics.
