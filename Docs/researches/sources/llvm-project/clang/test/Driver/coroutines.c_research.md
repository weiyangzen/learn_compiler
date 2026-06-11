# Research: sources/llvm-project/clang/test/Driver/coroutines.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/coroutines.c`
- Purpose: ensures plain C compilation does not imply `-fcoroutines`.
- Important config: single `CHECK-NO-CORO-NOT`.
- Integration role: protects language-mode separation.
- Risk/study note: tiny regression test only.
