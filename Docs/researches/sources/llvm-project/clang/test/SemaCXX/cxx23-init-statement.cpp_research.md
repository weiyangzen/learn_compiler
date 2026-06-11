# Research: sources/llvm-project/clang/test/SemaCXX/cxx23-init-statement.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx23-init-statement.cpp`
Purpose: tests C++23 allowance of alias declarations in init-statements for `if` and both `for` forms. Important symbols are `using U = decltype([]{ return 42;})` as the positive case and `decltype([]{}.foo)` as an instantiation-triggered error. Integration role is parser/Sema coverage for the new init-statement grammar in templates.
