# Research: sources/llvm-project/clang/test/DebugInfo/CXX/object-pointer.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/object-pointer.cpp`
Exercises object-pointer marking in C++23: implicit `this` on `bar` should be artificial plus `DIFlagObjectPointer`, while explicit object parameter `this Foo&&` on `explicit_this` should be object-pointer-only on the user-visible arg. It integrates newer C++ method syntax with subroutine type and local-variable flags, where misclassification would confuse debugger treatment of object parameters.
