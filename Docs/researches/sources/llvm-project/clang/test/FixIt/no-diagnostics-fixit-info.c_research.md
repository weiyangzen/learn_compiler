# Research: sources/llvm-project/clang/test/FixIt/no-diagnostics-fixit-info.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/no-diagnostics-fixit-info.c`
Purpose: checks `-fno-diagnostics-fixit-info` suppresses rendered fix-it snippets while keeping the diagnostic. Symbols/config: missing semicolon after `struct Foo`. Deps/integration: diagnostic printer flag behavior. Risks/study: ensures UI-only suppression does not affect error emission.
