# Research: sources/llvm-project/clang/test/Analysis/plist-macros-with-expansion-ctu.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/plist-macros-with-expansion-ctu.c`
Purpose: checks plist macro-expansion recording in CTU mode, distinguishing main-TU macros from macros expanded in imported ASTs. Important configuration is naive CTU plus `expand-macros=true`; key symbols are `F1/F2/F3/F_H` and macro `M`. Study note: the file explicitly documents a limitation: macro expansions from other translation units are not yet surfaced.
