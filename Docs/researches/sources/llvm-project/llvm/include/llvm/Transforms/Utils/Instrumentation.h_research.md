# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Instrumentation.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Instrumentation.h`
- Purpose: shared helpers/options for instrumentation passes including GCOV, frontend PGO, sanitizer coverage, indirect-call promotion, and debug-aware IR building.
- Important symbols/config: module flag check, entry-block split prep, string-global/comdat/large-section helpers; option structs `GCOVOptions`, `InstrProfOptions`, `SanitizerCoverageOptions`; `pgo::promoteIndirectCall`; `InstrumentationIRBuilder` auto-attaches debug locations.
- Dependencies/integration: spans `Module`, `Function`, `IRBuilder`, `Triple`, `OptimizationRemarkEmitter`, `Comdat`, profiling/runtime metadata, and debug info.
- Risks/study notes: many options are low-level ABI/runtime contract toggles (`NoRedZone`, `Atomic`, sampling, trace mode bits); `PrepareToSplitEntryBlock` exists specifically because some instructions must remain in entry blocks.
