# Research: sources/llvm-project/clang/test/Profile/c-unprofiled-blocks.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-unprofiled-blocks.c`
Purpose: ensures blocks with zero/no profile execution do not receive misleading branch-weight metadata. Important symbols are `never_called`, `dead_code`, and `main`; top-level profiled branches can get `!prof`, but unreachable inner branches must remain plain `br`/`switch`. Integration role: protects PGO consumers from false hot/cold hints on dead code. Study note: loop metadata may still exist; the key is absence of branch weights.
