# Research: sources/llvm-project/clang/test/Preprocessor/_Pragma-newline.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/Preprocessor/_Pragma-newline.c`
Purpose: ensures `_Pragma` handlers with invalid or synthetic source locations still emit semantic newlines in preprocessor output. Important case: `clang assume_nonnull begin/end`. Integration role: regression for output formatting around pragma handlers. Study note: the single `test` token between pragmas makes newline loss obvious.
