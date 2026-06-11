# Research: sources/llvm-project/clang/test/Lexer/cxx1y_digit_separators.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx1y_digit_separators.cpp`
Purpose: C++14 digit-separator conformance and UDL interaction test. Important symbols/config: covers integral/floating literals, `#line`, macro argument splitting with apostrophes, UCN/UTF-8 adjacency, and reserved literal operator names like `operator""ms`. Dependencies/integration: parallels the C2x file but adds C++ UDL-specific ambiguity. Risks/study notes: separator placement can change tokenization, not just diagnose locally.
