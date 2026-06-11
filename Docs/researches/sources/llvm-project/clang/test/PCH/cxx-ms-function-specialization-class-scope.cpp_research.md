# Research: sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-ms-function-specialization-class-scope.cpp`
Purpose: MS extension regression for explicit specialization of member function templates within class scope through PCH. Important symbols are `B<char>`, `f(ptr)`, `f<int>(99)`, and overload `f(100)`. Dependencies/integration: `-fms-extensions`, template/member specialization lookup, and warning persistence. Risk/study note: nonstandard extension semantics are the focus.
