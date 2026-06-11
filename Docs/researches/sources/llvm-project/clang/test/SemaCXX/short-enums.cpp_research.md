# Research: sources/llvm-project/clang/test/SemaCXX/short-enums.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/short-enums.cpp`
Tiny `-fshort-enums` crash test involving an enum non-type template parameter inside `sizeof(B<VALUE_1>)` within a `switch`. Symbols `E`, `A<T>`, and `B<Enum>` are minimal scaffolding. Integration role is ensuring enum-size mode does not break template instantiation / `sizeof` use in sema.
