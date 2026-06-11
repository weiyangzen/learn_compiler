# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/InstrumentorUtils.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/InstrumentorUtils.h`
- Purpose: support utilities for Instrumentor: specialized IR builder, argument caches, compact option bitsets, and filter evaluation.
- Important symbols: `InstrumentorIRBuilderTy`, `InstrumentationCaches`, `BaseConfigTy`, `evaluateFilter`.
- Dependencies/integration: `InstrumentorIRBuilderTy` owns an `IRBuilder` with insertion callbacks, a pool of reusable allocas, delayed-erasure tracking, epoch tagging of inserted instructions, and common type handles.
- Risks/study notes: builder destruction has side effects: it erases deferred instructions and returns allocas; users must respect lifetime. Epoch-based caching is central to pre/post instrumentation consistency and to not recomputing expensive argument materialization.
