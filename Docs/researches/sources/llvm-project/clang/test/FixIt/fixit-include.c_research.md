# Research: sources/llvm-project/clang/test/FixIt/fixit-include.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-include.c`
Purpose: tests include-style correction from angled to quoted local header. Symbols/config: missing `<fixit-include.h>`, local copied header, unknown pragma. Deps/integration: header search diagnostics and fix-it printer. Risks/study: only include spelling should change; unrelated pragma warning proves file still parses.
