# Research: sources/llvm-project/clang/test/Lexer/hexfloat.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/hexfloat.cpp`
- Purpose/integration: lexer/parser test for hexadecimal floating literals across C++98/11/14/17, including mandatory significand handling and C++17 feature warnings.
- Risks/study notes: also locks down pp-number lexing around `p[+-]`, token pasting, and user-defined-literal suffix ambiguity, which are common regression points in numeric tokenization.
