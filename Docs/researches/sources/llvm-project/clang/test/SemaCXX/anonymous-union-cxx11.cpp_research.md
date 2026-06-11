# Research: sources/llvm-project/clang/test/SemaCXX/anonymous-union-cxx11.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/anonymous-union-cxx11.cpp`
Purpose: minimal C++11 conformance check that anonymous unions inside classes permit valid constructs like `sizeof(bar::member)` and `static_assert` within the union body. Integration role is parser/Sema acceptance for standard anonymous-union features; low risk but useful as a clean no-diagnostics sentinel.
