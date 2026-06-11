# Research: sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroConditionalWrapper.h

Source group: `group-006243-71d4991b28f5`
Grouped report: `Docs/researches/groups/group-006243-71d4991b28f5_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Coroutines/CoroConditionalWrapper.h`
Purpose: module-pass wrapper that only runs an inner `ModulePassManager` if coroutine intrinsics are present. Important symbols: constructor from `ModulePassManager`, `run`, `printPipeline`, private `PM`. Dependencies: new PM module APIs. Integration role: pipeline optimization to skip coroutine pass stacks for non-coroutine modules. Risks/study notes: it is purely conditional orchestration; actual pass preservation details depend on implementation.
