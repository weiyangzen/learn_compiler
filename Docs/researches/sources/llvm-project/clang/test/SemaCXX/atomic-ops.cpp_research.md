# Research: sources/llvm-project/clang/test/SemaCXX/atomic-ops.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/atomic-ops.cpp`
Purpose: regression coverage for `__atomic_*` builtins in C++, especially first-argument lvalue conversion and template-derived object types. `PR28623` checks overloaded-function misuse; `X<void>* p, *q` verifies exchange/load/store/compare_exchange accept class types as operands. Integration role is builtin argument checking.
