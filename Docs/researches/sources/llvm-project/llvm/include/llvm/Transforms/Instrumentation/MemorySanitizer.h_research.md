# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemorySanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/MemorySanitizer.h`
Purpose: declares MemorySanitizer module instrumentation and its option bundle. Key symbols: `MemorySanitizerOptions` (`Kernel`, `TrackOrigins`, `Recover`, `EagerChecks`), ABI constructor overload, `MemorySanitizerPass`, `printPipeline`. Dependencies: module PM and `function_ref`. Integration: pass inserts runtime calls and exposes a compact option object used at pipeline construction. Risks/study notes: option combinations materially change runtime cost/diagnostic quality; comments note declaration insertion behavior when runtime hooks are absent.
