# Research: sources/llvm-project/clang/test/Lexer/raw-string-dlim-invalid.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/raw-string-dlim-invalid.cpp`
- Purpose/integration: validates diagnostics for invalid raw-string delimiters, specifically illegal `)` and newline in the delimiter prefix.
- Risks/study notes: this is a lexer-only correctness point; malformed raw delimiters are easy places for desynchronization bugs.
