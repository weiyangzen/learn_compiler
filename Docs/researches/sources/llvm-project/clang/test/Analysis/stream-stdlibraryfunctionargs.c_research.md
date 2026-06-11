# Research: sources/llvm-project/clang/test/Analysis/stream-stdlibraryfunctionargs.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/stream-stdlibraryfunctionargs.c`
- Purpose: compares diagnostics from `unix.Stream` and `unix.StdCLibraryFunctions` for the same stream APIs, especially nullability of `FILE *` arguments.
- Important config/symbols: three run modes (`stream`, `stdfunc`, `any`) validate both shared facts and checker-specific warning text. Typical pattern: `tmpfile()` may return null, and passing it to another stream API should trigger either a generic stream warning or a function-argument contract warning.
- Dependencies/integration: explicitly demonstrates overlap and differences between the two checkers rather than testing either in isolation.
- Risks/study notes: useful for spotting duplicated diagnostics or mismatched preconditions. The `any-warning` assertions on `fp != NULL` and return ranges confirm common symbolic facts survive regardless of which checker is enabled.
