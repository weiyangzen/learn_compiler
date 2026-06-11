# Research: sources/llvm-project/clang/test/SemaCXX/new-delete-predefined-decl.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/new-delete-predefined-decl.cpp`
- `Purpose / integration`: Confirms predefined global `operator new` declarations coexist with a user global template overload and support ordinary `new`.
- `Key points`: Under `TEMPLATE_OVERLOAD`, `template<typename T> void* operator new(size_t, T);` must not break parsing/lookup for `new(0) double`; plain `new double` must also work. This is a crash/lookup regression around predefined allocation declarations.
