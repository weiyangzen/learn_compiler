# Research: sources/llvm-project/clang/test/SemaCXX/address-space-references.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-space-references.cpp`
Purpose: ensures references preserve address-space identity during overload resolution and binding. `int_1`, `int_2`, and the overloaded `f0` declarations produce notes that explain why generic-AS and AS2 refs cannot bind an AS1 object. Integration role is reference binding diagnostics for qualified address spaces; useful study point is that the test checks note text as much as the final error.
