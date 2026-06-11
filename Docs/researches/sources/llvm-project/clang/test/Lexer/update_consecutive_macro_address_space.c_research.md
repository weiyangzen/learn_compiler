# Research: sources/llvm-project/clang/test/Lexer/update_consecutive_macro_address_space.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/update_consecutive_macro_address_space.c`
- Purpose/integration: `-print-stats` regression for source-location allocation when macro-argument expansions are split across multiple file IDs due to long expansions.
- Risks/study notes: this is internal lexer/source-manager behavior; the expected SLoc entry count documents a previous bug around consecutive macro expansion partitioning.
