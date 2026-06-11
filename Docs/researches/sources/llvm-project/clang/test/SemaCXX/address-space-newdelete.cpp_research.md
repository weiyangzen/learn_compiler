# Research: sources/llvm-project/clang/test/SemaCXX/address-space-newdelete.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/address-space-newdelete.cpp`
Purpose: same allocation/deallocation rule as above, but for numeric `address_space(1)` spelling and both plain and placement `new`. Important symbols are `int_1`, user-declared placement `operator new/new[]`, and the expected errors on scalar/array `new` plus `delete`/`delete[]`. Integration role is allocation semantics over qualified object types, with study value in showing placement `new` does not weaken the restriction.
