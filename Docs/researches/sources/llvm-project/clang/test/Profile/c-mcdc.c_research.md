# Research: sources/llvm-project/clang/test/Profile/c-mcdc.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-mcdc.c`
Purpose: base MC/DC test for `((a && b) || ((c && d) || (e && f)))`, including both optimized emission and `-disable-llvm-passes` intrinsic form. Important symbols are `@__profbm_test`, `@__profc_test`, `%mcdc.addr`, `llvm.instrprof.mcdc.parameters`, and `llvm.instrprof.mcdc.tvbitmap.update`. Integration role: documents the handoff between frontend emission and later profiling passes. Study note: `NOPROFPASS` shows the pre-lowered abstraction; `MCDC` shows the expanded IR contract.
