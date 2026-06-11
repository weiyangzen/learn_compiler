# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ExtractGV.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ExtractGV.h`
- Purpose: declares a pass for extracting selected `GlobalValue`s, likely for reduction/debugging workflows.
- Important symbols: `ExtractGVPass`, internal `SetVector<GlobalValue *> Named`, booleans `deleteStuff` and `keepConstInit`.
- Dependencies/integration: module pass using explicit global lists supplied by caller; `SetVector` preserves deterministic iteration while deduplicating.
- Risks/study notes: destructive semantics are configurable and likely strong; `keepConstInit` indicates special handling for constant initializers during extraction.
