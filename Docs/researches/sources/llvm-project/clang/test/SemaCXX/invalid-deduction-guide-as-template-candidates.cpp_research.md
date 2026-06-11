# Research: sources/llvm-project/clang/test/SemaCXX/invalid-deduction-guide-as-template-candidates.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-deduction-guide-as-template-candidates.cpp`
Purpose: rejects `Foo();` as a malformed deduction-guide declaration and ensures ordinary variable deduction `Foo vs;` reports viable-constructor/guide notes. Symbols/config: primary template `Foo<T>` only. Dependencies/integration: parser distinction between CTAD variable declarations and deduction-guide syntax. Risks/study: useful for understanding how a parenthesized declaration with no trailing return type is classified.
