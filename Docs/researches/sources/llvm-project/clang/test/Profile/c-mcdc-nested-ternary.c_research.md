# Research: sources/llvm-project/clang/test/Profile/c-mcdc-nested-ternary.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-mcdc-nested-ternary.c`
Purpose: checks MC/DC lowering for a ternary embedded inside a larger logical-AND chain. Important details are the single-byte `@__profbm_test`, one `%mcdc.addr`, and condition ID ordering for `c/d`, then `e`, then `f`. Integration role: confirms nested conditional expressions contribute correctly to a shared decision bitmap. Study note: the comments expose Clang’s internal condition numbering rather than source order alone.
