# Research: sources/llvm-project/clang/test/AST/conditionally-trivial-smfs-2.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/conditionally-trivial-smfs-2.cpp`
Small regression that a class template with a constructor template still gets the expected instantiated constructor in AST. `DefaultConstructibleWithTemplate<int>` is the focal symbol; role is to prevent omission/crash in conditionally trivial special-member analysis.
