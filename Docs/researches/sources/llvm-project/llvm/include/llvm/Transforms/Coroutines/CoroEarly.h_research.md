# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroEarly.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroEarly.h`
Purpose: required module pass for early lowering of coroutine intrinsics that abstract resume/destroy calling convention and frame layout details. Important symbol: `CoroEarlyPass::run`. Dependencies: new PM module pass API. Integration role: front end of coroutine lowering pipeline, before frame construction/splitting. Risks/study notes: comment emphasizes this handles “early” intrinsics only, not full coroutine lowering.
