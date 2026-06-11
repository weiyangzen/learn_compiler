# Research: sources/llvm-project/clang/test/Index/Inputs/Headers/crash.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/Headers/crash.h`
Header intentionally capable of forcing a compiler crash via `#pragma clang __debug crash` when `CRASH` is defined, while otherwise declaring `getCrashString()`. It is a crash-recovery input; risk is deliberate debug pragma behavior, not normal compilation semantics.
