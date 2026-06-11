# Research: sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-enabled-checkers.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-enabled-checkers.c`
Purpose: verifies enabled-checker listing and ordering when `unix.StdCLibraryFunctions` is present. Important output is the exact checker sequence, especially that `unix.Stream` precedes `unix.StdCLibraryFunctions` in the enabled set and weak deps appear. Integration role is analyzer registration/dependency wiring, not semantic analysis.
