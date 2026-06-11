# Research: sources/llvm-project/clang/test/Lexer/long-long.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/long-long.cpp`
- Purpose/integration: verifies diagnostics for `long long` in C89/C99/C++98/C++11 with `-pedantic-errors`, using a preprocessor expression to force literal parsing.
- Risks/study notes: key study point is mode-sensitive mapping: extension error in older modes, compatibility warning in C++11 with `-Wc++98-compat-pedantic`.
