# Research: sources/llvm-project/clang/test/Misc/working-directory.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/working-directory.c`
Tests `-working-directory` by including `working-directory.h` from `%S` while compiling `working-directory.c` by basename. Symbol `Foo bar;` just forces header use. Risk/study: path resolution rather than semantics.
