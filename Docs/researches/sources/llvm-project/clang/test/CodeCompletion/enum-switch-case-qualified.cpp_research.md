# Research: sources/llvm-project/clang/test/CodeCompletion/enum-switch-case-qualified.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/enum-switch-case-qualified.cpp`
Completion test for qualified enum constants in a `switch` over `M::N::C::Color`. The case-label completion list should offer the remaining enumerators with qualified names `N::C::...`, exercising scope rendering under nested namespaces and class enums.
