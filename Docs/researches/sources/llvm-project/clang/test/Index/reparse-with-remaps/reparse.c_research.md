# Research: sources/llvm-project/clang/test/Index/reparse-with-remaps/reparse.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/reparse-with-remaps/reparse.c`
Purpose: test reparsing under multiple remapped header versions. Local symbols are `foo` and its call to `bar`; the `RUN` line enables editing mode, brief comments, disables crash recovery, and supplies two remap slots for `test.h`. Dependency is `test.h` plus its remapped variants; study note: this file checks that reparsing with alternate in-memory headers stays stable around calls into header-declared APIs.
