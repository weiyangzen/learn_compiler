# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/RealtimeSanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/RealtimeSanitizer.h`
Purpose: declares module pass for realtime-safety instrumentation setup. Key symbols: `RealtimeSanitizerPass`, `LLVM_ABI run`. Dependencies: module PM. Integration: comments tie it to `compiler-rt` RTSan runtime and ctor/init creation, plus function entry/exit hooks for annotated functions. Risks/study notes: runtime ABI is external and important even though hooks are not declared here.
