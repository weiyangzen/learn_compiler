# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/InstrProfiling.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/InstrProfiling.h`
Purpose: declares lowering of frontend/IR profile instrumentation to runtime form. Key symbols: `InstrProfilingLoweringPass`, stored `InstrProfOptions`, `IsCS`, `LLVM_ABI run`. Dependencies: `Instrumentation.h` for profiling options and module PM. Integration: module pass bridges earlier instrumentation to final runtime data structures, including context-sensitive mode. Risks/study notes: `Options` and `IsCS` are immutable pass state, so pipeline construction determines output format behavior.
