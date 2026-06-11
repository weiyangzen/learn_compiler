# Research: sources/llvm-project/clang/test/SemaCXX/invalid-template-declaration.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-declaration.cpp`
Purpose: rejects a templated non-static data member declaration. Symbols/config: `struct S { template <typename> int i; };`. Dependencies/integration: simple rule-enforcement test. Risks/study: none beyond parser clarity.
