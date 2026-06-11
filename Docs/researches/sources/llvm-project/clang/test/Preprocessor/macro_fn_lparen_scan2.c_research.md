# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_lparen_scan2.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_lparen_scan2.c`
Purpose: another left-paren scan test, specifically when a macro expands to a function-like macro identifier separated by space. Important symbols are `F(a)` and `FUNC(a)`. Integration role: checks final tokenization yields `FUNC (3 +1);` rather than an incorrectly collapsed or missed expansion. Study note: spacing in output is part of the tested contract.
