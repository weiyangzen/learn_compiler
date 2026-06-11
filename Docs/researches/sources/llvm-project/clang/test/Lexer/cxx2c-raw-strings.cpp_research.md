# Research: sources/llvm-project/clang/test/Lexer/cxx2c-raw-strings.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx2c-raw-strings.cpp`
Purpose: tests expanded raw-string delimiter character set in C++2c. Important symbols/config: backtick, `@`, and `$` in delimiters warn as extensions pre-C++26 and as pre-C++26 incompatibilities in C++2c; invalid delimiter characters like backslash and space still error. Dependencies/integration: lexer grammar versioning for raw-string delimiters. Risks/study notes: delimiter-character policy now depends on both active standard and compatibility warnings.
