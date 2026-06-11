# Research: sources/llvm-project/clang/test/Analysis/cstring-uninitread-notes.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-uninitread-notes.c`
Diagnostic-path test for `alpha.unix.cstring.UninitializedRead`. `maybeWrite` conditionally skips `memcpy`, then `returning_without_writing_to_memcpy` copies from a possibly uninitialized `block`; expected notes explain both the skipped write and the partially undefined source region.
