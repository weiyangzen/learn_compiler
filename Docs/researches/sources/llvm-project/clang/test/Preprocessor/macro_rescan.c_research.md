# Research: sources/llvm-project/clang/test/Preprocessor/macro_rescan.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_rescan.c`
Purpose: tests rescan behavior when a macro expands to another macro name, with and without parentheses preserved as ordinary tokens. Important symbols are `M1(a)` and `M2(b)`. Integration role: distinguishes `M2(M1)(17)` becoming `(17 +1)` from `(M2(M1))(17)` becoming `(M1)(17)`. Study note: parentheses placement alone changes whether the second expansion happens.
