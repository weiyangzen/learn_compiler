# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_lparen_scan.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_lparen_scan.c`
Purpose: checks that object-like expansion to a function-like macro name only triggers a call when followed by `(` after rescanning. Important symbols are `A`, `foo()`, and temporary `X`. Integration role: validates lookahead for `(` across macro replacement boundaries and line breaks. Study note: this is a classic “lparen scan” regression file.
