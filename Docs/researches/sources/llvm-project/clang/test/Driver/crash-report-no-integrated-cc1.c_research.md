# Research: sources/llvm-project/clang/test/Driver/crash-report-no-integrated-cc1.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crash-report-no-integrated-cc1.c`
- Purpose: documents that with `-fno-integrated-cc1`, a cc1 crash propagates as a signal instead of integrated crash recovery.
- Important symbols/config: `#pragma clang __debug parser_crash`, `not %crash_opt %clang ... -fno-integrated-cc1`.
- Integration role: negative behavior boundary for out-of-process cc1.
- Risk/study note: intentionally no FileCheck; success is the failing process behavior itself.
