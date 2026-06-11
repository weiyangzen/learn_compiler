# Research: sources/llvm-project/clang/test/Sema/no-format-y2k-turnsoff-format.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/no-format-y2k-turnsoff-format.c`
- Purpose: verifies `-Wno-format-y2k` disables only Y2K-format warnings, not core `-Wformat` type checking.
- Key symbols: `foo` with `format(printf, 1, 2)`, mismatched call `foo("%s", a)`.
- Integration/risk/study: warning-group partitioning test.
