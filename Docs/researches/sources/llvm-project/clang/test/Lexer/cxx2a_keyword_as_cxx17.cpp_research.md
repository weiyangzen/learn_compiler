# Research: sources/llvm-project/clang/test/Lexer/cxx2a_keyword_as_cxx17.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx2a_keyword_as_cxx17.cpp`
Purpose: C++20-compat warnings for newly reserved keywords used as identifiers in C++17. Important symbols/config: covers coroutine keywords, `char8_t`, `concept`, `requires`, `consteval`, `constinit`, plus a macro-based `concept` usage that remains valid. Dependencies/integration: similar to the C++11-compat keyword test but for the C++20 promotion set. Risks/study notes: ensures warning coverage does not overfire on macro-emitted constructs.
