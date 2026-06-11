# Research: sources/llvm-project/llvm/include/llvm-c/Transforms/PassBuilder.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Transforms/PassBuilder.h`
- Purpose: C interface to LLVM’s new pass manager via pass-pipeline strings.
- Important symbols/config: `LLVMPassBuilderOptionsRef`; `LLVMRunPasses`, `LLVMRunPassesOnFunction`; option setters for verifier, debug logging, AA pipeline, loop/vectorization/unrolling knobs, LICM caps, call-graph profiling, merge-functions, and inliner threshold.
- Dependencies/integration: depends on `Error.h`, `TargetMachine.h`, `Types.h`, `Visibility.h`; intended to run optimization/analysis pipelines over modules or functions using the same textual pipeline format as `opt -passes=...`.
- Risks/study notes: `LLVMPassBuilderOptionsSetAAPipeline` does not copy the provided string, so caller lifetime must outlive the options object. `LLVMRunPasses*` returns `LLVMErrorRef`, aligning this API with the newer error model rather than `LLVMBool`.
