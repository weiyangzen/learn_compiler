# Research: sources/llvm-project/clang/test/PCH/cxx-using.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-using.cpp`
Purpose: verifies using-declaration-imported overload sets behave correctly. Important symbols are `D s; s.f();` expecting no matching member because `D` exposes `B::f(char)` and `D::f(int)` only. Dependencies/integration: using-declaration serialization and overload resolution. Risk/study note: note references into the header confirm imported candidates are visible.
