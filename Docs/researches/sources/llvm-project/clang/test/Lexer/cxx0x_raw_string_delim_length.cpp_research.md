# Research: sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_delim_length.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx0x_raw_string_delim_length.cpp`
Purpose: raw-string delimiter length limit test. Important symbols/config: `str4` uses a delimiter longer than 16 characters and expects `raw string delimiter longer than 16 characters` plus follow-on parse error. Dependencies/integration: pure lexer grammar for C++11 raw strings. Risks/study notes: recovery quality is explicitly noted as imperfect.
