# Research: sources/llvm-project/clang/test/Analysis/override-werror.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/override-werror.c`
Purpose: driver-level test showing analyzer warnings still appear under `-Werror`, and only become hard errors with `-analyzer-werror`. Important symbols are a frontend warning (`int;`) and an analyzer null-deref warning; integration role is command-line behavior separation between compiler warnings and analyzer diagnostics.
