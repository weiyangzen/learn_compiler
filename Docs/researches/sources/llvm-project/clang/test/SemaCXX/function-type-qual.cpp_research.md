# Research: sources/llvm-project/clang/test/SemaCXX/function-type-qual.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/function-type-qual.cpp`
Purpose: rejects illegal cv-qualifiers on non-member function types, function pointers/references, static member functions, and allocation/deallocation operators. Symbols/config: typedef `cfn`, class `C`, namespace `GH79748`, plus a small array-decay template regression. Dependencies/integration: semantic enforcement of where function type qualifiers are permitted. Risks/study: the `new`/`delete` operator cases are important because they are implicitly static and can regress separately from ordinary methods.
