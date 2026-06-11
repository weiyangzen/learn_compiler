# Research: sources/llvm-project/clang/test/SemaCXX/invalid-template-specifier.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/invalid-template-specifier.cpp`
Purpose: crash-regression around invalid `template` keyword usage in declarations and qualified calls. Symbols/config: `const template basic_istream<char>;` and `S::template y<char>(1)` inside template class `Y`. Dependencies/integration: parser/Sema recovery test. Risks/study: diagnostics are not the focus; stability is.
