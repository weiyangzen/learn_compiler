# Research: sources/llvm-project/clang/test/Lexer/half-literal.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/half-literal.cpp`
Purpose: negative tests around half-precision-looking literal suffixes. Important symbols/config: `1.0h` should be treated as missing UDL, `1.0H` as invalid suffix, and `_Float16` initializers `1.f166` / `1.f1` must reject ambiguous suffixes. Dependencies/integration: lexer suffix parsing vs UDL resolution. Risks/study notes: guards against accidentally treating `h`-like spellings as builtin half literals.
