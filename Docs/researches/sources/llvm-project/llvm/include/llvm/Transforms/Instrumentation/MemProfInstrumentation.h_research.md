# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfInstrumentation.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemProfInstrumentation.h`
Purpose: declares function and module passes for memory-profiler instrumentation. Key symbols: `MemProfilerPass`, `ModuleMemProfilerPass`, both `LLVM_ABI`, both required-pass mixins. Dependencies: function/module PM. Integration: split API suggests per-function access instrumentation plus module-level setup or allocation profiling wiring. Risks/study notes: comments frame runtime replacement of `malloc`/`free` as part of the model, so runtime linkage is part of the effective contract.
