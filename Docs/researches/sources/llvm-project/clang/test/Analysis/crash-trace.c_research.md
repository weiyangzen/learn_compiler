# Research: sources/llvm-project/clang/test/Analysis/crash-trace.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/crash-trace.c`
Crash-recovery diagnostic-format test for analyzer stack traces. `clang_analyzer_crash()` is called through `inlined()` from `test()`, and FileCheck asserts language-specific call-stack spellings in the emitted crash report.
