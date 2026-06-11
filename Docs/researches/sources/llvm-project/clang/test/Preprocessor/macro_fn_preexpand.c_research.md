# Research: sources/llvm-project/clang/test/Preprocessor/macro_fn_preexpand.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_fn_preexpand.c`
Purpose: demonstrates pre-expansion of macro arguments and the suppression of pre-expansion by `##`. Important symbol `A(X)` is first `1 X`, then redefined as `1 ## X`. Integration role: checks the standard distinction between ordinary substitution and token-pasting contexts. Study note: the contrasted outputs `1 1 X` vs `1A(X)` are the key lesson.
