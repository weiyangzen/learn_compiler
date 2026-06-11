# Research: sources/llvm-project/clang/test/SemaCXX/anonymous-union-export.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/anonymous-union-export.cpp`
Purpose: module/export rule test for anonymous unions at namespace scope. It shows that exported anonymous unions must still be `static`, and their internal-linkage members (`a`, `b`) cannot be exported. Integration role is C++20 modules plus linkage diagnostics.
