# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/NumericalStabilitySanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/NumericalStabilitySanitizer.h`
Purpose: declares NSan module pass for duplicated higher-precision floating-point computation. Key symbols: `NumericalStabilitySanitizerPass`, `LLVM_ABI run(Module&, ModuleAnalysisManager&)`. Dependencies: module PM. Integration: sanitizer-style instrumentation pass with no visible knobs in this header. Risks/study notes: lack of options here implies any policy switches live elsewhere; interface is intentionally narrow.
