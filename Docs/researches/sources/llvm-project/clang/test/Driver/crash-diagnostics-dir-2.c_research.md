# Research: sources/llvm-project/clang/test/Driver/crash-diagnostics-dir-2.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir-2.c`
- Purpose: checks explicit `-fcrash-diagnostics-dir` lowering.
- Important config: presence/absence of `"-crash-diagnostics-dir=mydumps"` on `-###`.
- Integration role: basic option propagation test.
- Risk/study note: simple complement to the runtime crash reproducer tests.
