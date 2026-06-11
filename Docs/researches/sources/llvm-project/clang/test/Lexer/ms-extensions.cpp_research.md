# Research: sources/llvm-project/clang/test/Lexer/ms-extensions.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/ms-extensions.cpp`
- Purpose/integration: checks reserved-user-defined-literal warning wording in C++98 when MS extensions allow adjacent string/identifier patterns.
- Risks/study notes: this is mostly diagnostic regression coverage for future-C++ parsing ambiguity around literal suffixes.
