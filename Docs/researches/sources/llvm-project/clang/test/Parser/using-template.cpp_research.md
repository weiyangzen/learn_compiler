# Research: sources/llvm-project/clang/test/Parser/using-template.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/using-template.cpp`
- Purpose: ensures `template` is rejected after `using`.
- Key details: covers class-scope using-declarations, `using namespace`, nested repeated `template`, and alias-template declarations. Diagnostics consistently say the `template` keyword is not permitted after `using`.
- Integration/risk/study notes: narrow grammar rejection test.
