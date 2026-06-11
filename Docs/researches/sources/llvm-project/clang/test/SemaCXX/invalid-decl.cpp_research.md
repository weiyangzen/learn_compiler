# Research: sources/llvm-project/clang/test/SemaCXX/invalid-decl.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-decl.cpp`
Purpose: checks that friend declarations with default arguments must be the only declaration, including both template and non-template friend definitions. Symbols/config: `test1::bar` and `test2::bar`. Dependencies/integration: straightforward friend/default-argument rule enforcement. Risks/study: tiny but complementary to the larger friend suites.
