# Research: sources/llvm-project/clang/test/APINotes/methods.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/methods.cpp`
- Purpose: validates APINotes targeting of C++ methods, operators, nested methods, and methods under linkage specs.
- Important symbols/config: many AST-dump `RUN`s; `CHECK` expects `UnavailableAttr` with distinct strings on each selected method/operator.
- Dependencies/integration: includes `Methods.h`.
- Risks/study notes: operator overloads are explicitly tested, which matters because name matching for operators differs from regular identifiers.
