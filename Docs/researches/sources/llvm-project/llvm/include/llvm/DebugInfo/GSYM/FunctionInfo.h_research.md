# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/FunctionInfo.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/FunctionInfo.h`
Defines the main per-function GSYM payload and documents its on-disk tuple-based optional-info encoding. Important symbols are `Range`, `Name`, optional `LineTable`, `InlineInfo`, `MergedFunctionsInfo`, `CallSiteInfoCollection`, `EncodingCache`, plus `decode`, `encode`, `cacheEncoding`, and `lookup`; comparison operators intentionally rank richer debug info later. Dependencies span nearly the whole GSYM model (`LineTable`, `InlineInfo`, `MergedFunctionsInfo`, `StringTable`, `LookupResult`, `CallSiteInfo`). Risks/study notes: versioned binary compatibility lives here, padding/alignment behavior is explicit, and lookup is optimized to avoid full decode, so this is the primary ABI/data-layout study point.
