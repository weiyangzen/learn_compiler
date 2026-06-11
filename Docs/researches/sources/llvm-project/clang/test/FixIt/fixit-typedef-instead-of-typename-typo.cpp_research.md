# Research: sources/llvm-project/clang/test/FixIt/fixit-typedef-instead-of-typename-typo.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-typedef-instead-of-typename-typo.cpp`
Purpose: typo-correction test suggesting `typename` inside template parameter list and speculative parse recovery afterward. Symbols/config: `template <typename A, typedef B>`, dependent `B member`. Deps/integration: parser typo recovery plus parseable fixit output. Risks/study: correction must unlock later parsing without cascading bogus type errors.
