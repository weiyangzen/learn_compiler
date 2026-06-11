# Research: sources/llvm-project/clang/test/Analysis/malloc-static-storage.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-static-storage.cpp`
- Purpose: explores leak detection when heap pointers are stored in static locals and escape or get overwritten later.
- Key configuration: `core,unix.Malloc`.
- Important symbols: `conditional_malloc`, `malloc_twice`, `malloc_escape`, `malloc_escape_reversed`, `malloc_return_static`, `malloc_unreachable`, `malloc_cond`.
- Dependencies: helper hooks `escape`, `next_statement`, `free_whatever_escaped`.
- Integration role: tests delayed leak reporting tied to static-storage updates rather than ordinary scope exits.
- Risks/study notes: several `FIXME` comments mark known false positives/negatives once static pointers escape or are reused across calls.
