# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroElide.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroElide.h`
Purpose: required function pass for coroutine frame allocation elision and direct-call simplification. Important symbol: `CoroElidePass::run(Function&, FunctionAnalysisManager&)`. Dependencies: new PM function pass API. Integration role: local optimization pass after splitting/lowering has introduced frame allocation and resume/destroy indirections. Risks/study notes: scope is per-function, so interprocedural eligibility likely must already be encoded structurally.
