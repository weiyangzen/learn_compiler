# Research: sources/llvm-project/clang/test/Lexer/keywords_test.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/keywords_test.cpp`
- Purpose/integration: C++ keyword table test across C++03/11/20 plus declspec/MS/Borland modes, using `__is_identifier` and type probes for keyword-like fundamental types.
- Risks/study notes: distinguishes standard keywords, extension keywords, and future-keyword warnings; also codifies MS behavior where `static_assert` is treated as a keyword in all modes.
