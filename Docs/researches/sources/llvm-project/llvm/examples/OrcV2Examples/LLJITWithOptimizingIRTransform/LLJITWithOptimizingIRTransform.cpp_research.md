# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithOptimizingIRTransform/LLJITWithOptimizingIRTransform.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithOptimizingIRTransform/LLJITWithOptimizingIRTransform.cpp`
Installs `MyOptimizationTransform` on the `IRTransformLayer`, using a legacy module pass manager with `createTailCallEliminationPass` and `createCFGSimplificationPass`, and prints IR before/after optimization. It integrates as a materialization-time transform over the recursive factorial example; the main study note is that ORCv2 transforms can rewrite IR transparently, while risks are that the pipeline is intentionally tiny and debug-output heavy.
