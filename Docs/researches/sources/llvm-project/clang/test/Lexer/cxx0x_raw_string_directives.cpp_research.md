# Research: sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_directives.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_directives.cpp`
Purpose: tests that raw-string lexing inside preprocessor directives behaves correctly across language modes. Important symbols/config: the `#if 0` branch contains `R"(` and the `#else` branch produces `#error in c++98 only)"`; only C++98 should complain. Dependencies/integration: lexer must not let raw-string syntax confuse directive parsing and conditional skipping. Risks/study notes: edge case at the boundary between PP lexing and token lexing.
