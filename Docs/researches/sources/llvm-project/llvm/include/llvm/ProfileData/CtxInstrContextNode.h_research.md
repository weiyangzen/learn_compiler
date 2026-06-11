# Research: sources/llvm-project/llvm/include/llvm/ProfileData/CtxInstrContextNode.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/CtxInstrContextNode.h`

- Purpose: defines the in-memory layout for contextual profiling trees shared exactly between LLVM and compiler-rt runtime code.
- Important symbols/config:
  - `ctx_profile::ContextNode`: fixed header (`Guid`, `Next`, `NumCounters`, `NumCallsites`) plus inline trailing arrays for counters and subcontext pointers.
  - Layout helpers: `getAllocSize`, `counters()`, `subContexts()`, `entrycount()`, `size()`.
  - Macro `CTXPROF_FUNCTION_DATA(...)`: schema macro for contextual profiling runtime function-data fields.
  - `ProfileWriter`: abstract sink for contextual and flat profile sections.
- Dependencies: only C integer/stdlib headers; intentionally minimal because layout must match runtime.
- Integration role: LLVM instrumentation/runtime code uses this exact physical layout to increment counters, link subcontexts, and export contextual profile trees.
- Risks:
  - Header explicitly requires exact duplication with `compiler-rt/lib/ctx_profile/CtxInstrContextNode.h`; any divergence is an ABI break between producer and consumer.
  - Inline trailing-array layout means alignment/size changes are dangerous and tightly coupled to lowering code.
- Study notes: this file is primarily an ABI contract, not an algorithmic component.
