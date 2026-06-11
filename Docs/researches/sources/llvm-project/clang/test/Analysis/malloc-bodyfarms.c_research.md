# Research: sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-bodyfarms.c`
- Purpose: regression tests that body-farmed/system-modeled block APIs do not accidentally perturb malloc state.
- Key configuration: blocks enabled, `core,unix`.
- Important symbols: `dispatch_sync`, `dispatch_block_t`, and two leak tests around `calloc`.
- Dependencies: body farm model for `dispatch_sync`.
- Integration role: proves analyzer can inline/model the callback-capable API without losing track of heap ownership.
- Risks/study notes: both tests are no-crash first, leak-detection second.
