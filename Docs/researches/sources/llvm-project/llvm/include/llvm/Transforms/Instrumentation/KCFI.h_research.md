# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/KCFI.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/KCFI.h`
Purpose: declares generic KCFI lowering for targets without backend support for operand-bundle lowering. Key symbols: `KCFIPass`, `LLVM_ABI run(Function&, FunctionAnalysisManager&)`. Dependencies: function PM only. Integration: frontend/midend fallback for control-flow integrity checks on indirect calls. Risks/study notes: target/backend capability detection is not visible here, but this pass exists specifically to preserve KCFI semantics when backend lowering is absent.
