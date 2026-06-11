# Research: sources/llvm-project/clang/test/Sema/incomplete-call.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incomplete-call.c`
Purpose: rejects calling or passing incomplete struct types by value. Important symbols/config: forward `struct foo`, function `a` returning it, `b` taking it, unprototyped `c`, and casts from `void *`; integration role is incomplete-type usage checking in calls; risk/study note: both return-type and argument-type completeness are exercised.
