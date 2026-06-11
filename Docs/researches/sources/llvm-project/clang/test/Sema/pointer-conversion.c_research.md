# Research: sources/llvm-project/clang/test/Sema/pointer-conversion.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pointer-conversion.c`
- Purpose: checks nested-qualifier discard warnings in pointer conversions.
- Key symbols: `char const ** c2 = &c;`, `dchar *** c3 = &c2;`, `char ** c5 = &c4;`.
- Integration/risk/study: concise regression for “discards qualifiers in nested pointer types” diagnostics.
