# Research: sources/llvm-project/clang/test/VFS/relative-path-errors.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/relative-path-errors.c`
Purpose: checks that diagnostics still reference the user-facing relative source path when compiling from a temporary directory, with and without an overlay mapping the source file. The bogus token `foobarbaz` forces the error. Study note: this is about diagnostic path preservation, not overlay semantics.
