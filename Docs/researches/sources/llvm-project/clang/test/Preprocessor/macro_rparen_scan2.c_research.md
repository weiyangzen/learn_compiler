# Research: sources/llvm-project/clang/test/Preprocessor/macro_rparen_scan2.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_rparen_scan2.c`
Purpose: another right-paren scan test, this time with a macro that expands directly to `)`. Important symbols are `R_PAREN` and `FUNC(a)`. Integration role: ensures `FUNC(1 R_PAREN )` is accepted and expands to `1`. Study note: useful for studying how macro-expanded delimiters participate in argument matching.
