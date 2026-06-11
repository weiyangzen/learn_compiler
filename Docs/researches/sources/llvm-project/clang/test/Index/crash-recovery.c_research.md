# Research: sources/llvm-project/clang/test/Index/crash-recovery.c

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/crash-recovery.c`
Purpose: baseline parse-crash recovery test using `#pragma clang __debug crash`. Integration/risk: it distinguishes normal crash-recovery behavior from `LIBCLANG_DISABLE_CRASH_RECOVERY=1`, so this file documents the expected user-visible failure mode boundary.
