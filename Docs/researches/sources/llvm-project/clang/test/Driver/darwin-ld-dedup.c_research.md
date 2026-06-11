# Research: sources/llvm-project/clang/test/Driver/darwin-ld-dedup.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-ld-dedup.c`
Purpose: tests when Darwin driver adds linker `-no_deduplicate`. Key threshold is `-mlinker-version=262`; explicit `-O0/-O1` and implicit compile+link `O0` enable it, while pure link or higher opts do not. Role: pins optimization-level-to-linker behavior. Risk: implicit optimization semantics and ld64-version gates are easy to mis-handle.
