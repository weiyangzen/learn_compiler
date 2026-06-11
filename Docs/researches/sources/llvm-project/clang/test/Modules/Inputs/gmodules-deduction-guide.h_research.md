# Research: sources/llvm-project/clang/test/Modules/Inputs/gmodules-deduction-guide.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/gmodules-deduction-guide.h`
Defines `A`, template `S(const A&)`, deduction guide `S(const A&) -> S<A>`, and `typedef decltype(S(A())) Type0;`. Role is deduction-guide serialization/import test.
