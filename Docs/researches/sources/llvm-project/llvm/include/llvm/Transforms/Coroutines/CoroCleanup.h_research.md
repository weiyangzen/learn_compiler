# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroCleanup.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroCleanup.h`
Purpose: required module pass that lowers remaining coroutine intrinsics after other coroutine transforms. Important symbol: `CoroCleanupPass::run(Module&, ModuleAnalysisManager&)`. Dependencies: new PM module pass API. Integration role: late cleanup/finalization step in coroutine pipelines. Risks/study notes: as a `RequiredPassInfoMixin`, this is intended to always run when scheduled.
