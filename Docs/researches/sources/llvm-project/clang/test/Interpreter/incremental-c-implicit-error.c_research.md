# Research: sources/llvm-project/clang/test/Interpreter/incremental-c-implicit-error.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/incremental-c-implicit-error.c`
Purpose: verifies C17 incremental mode diagnoses implicit function declarations yet still accepts later real definitions without bogus conflicts. Important symbols: undeclared `a()`, later `void a()`, repeated call, `x`, `%quit`. Integration: tests diagnostic recovery and symbol resolution in C mode. Risk/study: explicitly tied to a regression issue.
