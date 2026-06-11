# Research: sources/llvm-project/clang/test/CodeCompletion/member-access.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/member-access.cpp`
Major C++ member-access suite covering inheritance, `operator->`, dependent bases, template aliases, overload resolution by cv/ref qualifiers, fix-its, recovery expressions, and member lookup through dependent smart pointers/nested classes. This is one of the central completion behavior specs; key risk areas are hidden-base members, dependent-type lookup, and preserving correct return-type-sensitive overload pruning.
