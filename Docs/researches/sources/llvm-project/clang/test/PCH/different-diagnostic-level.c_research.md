# Research: sources/llvm-project/clang/test/PCH/different-diagnostic-level.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/different-diagnostic-level.c`
Purpose: checks a PCH built with aggressive diagnostics can be consumed with `-w` and still parse/use imported decls. Important symbols are `extern int foo;` and `f()` referencing undeclared `bar` to prove parsing continued in the TU. Dependencies/integration: diagnostic-option mismatch tolerance. Risk/study note: this is about PCH compatibility policy, not semantic content.
