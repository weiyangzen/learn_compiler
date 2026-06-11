# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/HWAddressSanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/HWAddressSanitizer.h`
Purpose: declares HWASan module instrumentation and shared access-info bit encoding. Key symbols: `HWAddressSanitizerOptions` (`CompileKernel`, `Recover`, `DisableOptimization`), `HWAddressSanitizerPass`, `printPipeline`, namespace `HWASanAccessInfo` with bit positions and `RuntimeMask`. Dependencies: pass manager, `function_ref`, `raw_ostream`. Integration: options control codegen/runtime contract, while `HWASanAccessInfo` is explicitly shared with the backend/runtime and therefore ABI-relevant. Risks/study notes: the access-info enum layout is a binary contract; changes would affect pass/backend/runtime interoperability.
