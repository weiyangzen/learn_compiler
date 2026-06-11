# Research: sources/llvm-project/clang/test/Lexer/cxx1y_binary_literal.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx1y_binary_literal.cpp`
Purpose: C++14 binary-literal parsing and UDL interaction test. Important symbols/config: valid `0b...` forms, `decltype` on literal types, `operator""_foo`, and invalid cases like `0b1234`, `0b10010f`, and bare `0b`. Dependencies/integration: lexer must differentiate bad digits from suffix parsing. Risks/study notes: comment notes future standard suffixes starting with `[a-f]` could require parser changes.
