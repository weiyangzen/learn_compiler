# Research: sources/llvm-project/clang/test/Analysis/globals-are-not-always-immutable.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/globals-are-not-always-immutable.c`
- Purpose: explicit test that only truly immutable globals retain constraints across global invalidation.
- Important symbols: `errno`, `my_const_user_global`, `my_mutable_user_global`, `my_const_system_global`, `my_mutable_system_global`.
- Integration/risk notes: shows `errno` and mutable globals become `UNKNOWN` after `invalidate_globals()`, while const globals keep their constraints.
