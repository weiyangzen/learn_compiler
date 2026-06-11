# Research: sources/llvm-project/clang/test/Lexer/cxx2a-spaceship.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx2a-spaceship.cpp`
Purpose: tokenization and compatibility test for `<=>` across C++17/C++20. Important symbols/config: overloads `operator<=` and optionally `operator<=>`, template `X<operator<=>...>`, macro pasting that forms `<=>`, and preprocessing output checks showing how adjacent tokens split in each standard. Dependencies/integration: lexer tokenization and PP token-pasting rules changed in C++20. Risks/study notes: this is about token boundaries as much as operator support.
