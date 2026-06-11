# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/InlineInfo.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/InlineInfo.h`
Defines recursive inline-call metadata for functions, including ranges, call site file/line, and nested children. Key APIs are `lookup` for fast address-to-inline-stack enrichment, `getInlineStack` for decoded data, and binary `decode`/`encode`; ordering/comparison prefers entries with more inline detail. Dependencies include `ExtractRanges`, `LineEntry`, `LookupResult`, `GsymReader`, and `GsymDataExtractor`, and the integration role is filling inlined call stacks during symbolication. Risks/study notes: comments make containment invariants explicit: child ranges must be sorted and contained by parent/function ranges, otherwise lookups can silently fail.
