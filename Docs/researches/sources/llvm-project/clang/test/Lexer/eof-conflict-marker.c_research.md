# Research: sources/llvm-project/clang/test/Lexer/eof-conflict-marker.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/eof-conflict-marker.c`
Purpose: combines EOF-without-newline handling and conflict-marker diagnostics. Important symbols/config: ends with `>>>> ORIGINAL` / `<<<<` and expects both conflict-marker and syntax errors. Dependencies/integration: same low-level end-buffer behavior as other EOF tests, but through conflict-marker recognition. Risks/study notes: fragile to file-ending edits.
