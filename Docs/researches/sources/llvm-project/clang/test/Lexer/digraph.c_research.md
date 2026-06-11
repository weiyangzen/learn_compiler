# Research: sources/llvm-project/clang/test/Lexer/digraph.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/digraph.c`
Purpose: verifies digraph support toggled by `-fdigraphs` / `-fno-digraphs`. Important symbols/config: when enabled, `%:include`, `%:ifndef`, `<: :>`, and `<% %>` act as normal tokens; when disabled, the same spellings generate syntax errors. Dependencies/integration: lexer alternate-token tables plus command-line option precedence. Risks/study notes: freestanding mode avoids unrelated header assumptions.
