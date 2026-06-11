# Research: sources/llvm-project/clang/test/Lexer/cxx0x_keyword_as_cxx98.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx0x_keyword_as_cxx98.cpp`
Purpose: compatibility-warning test for C++11 keywords used as identifiers in C++98. Important symbols/config: macro tricks hide some spellings, while `nullptr`, `decltype`, `alignof`, `char16_t`, `constexpr`, etc. are declared as identifiers and should warn under `-Wc++11-compat`. Dependencies/integration: lexer/parser must preserve enough origin info to warn even through some macro expansion patterns. Risks/study notes: demonstrates keyword migration behavior without making the file ill-formed in C++98.
