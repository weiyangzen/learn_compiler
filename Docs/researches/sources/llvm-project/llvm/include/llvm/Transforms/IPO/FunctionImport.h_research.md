# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionImport.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/FunctionImport.h`
- Purpose: central ThinLTO importing API: import planning, import list representation, backend import execution, dead-symbol/index updates, and ThinLTO finalization/internalization helpers.
- Important symbols: `FunctionImporter`, `ImportFailureReason`, `ImportFailureInfo`, `ImportThresholdsTy`, `ImportIDTable`, `ImportMapTy`, `SortedImportList`, `ImportListsTy`, `ExportSetTy`, `ModuleLoaderTy`, plus top-level functions like `ComputeCrossModuleImport`, `computeDeadSymbolsAndUpdateIndirectCalls`, `gatherImportedSummariesForModule`, `thinLTOFinalizeInModule`, `thinLTOInternalizeModule`.
- Dependencies/integration: deeply tied to `ModuleSummaryIndex`, `GlobalValueSummary`, GUIDs, imported declaration/definition distinction, and on-demand module loading; exposes both planning-time and backend-time utilities.
- Risks/study notes: the 32-bit import-ID encoding is a key memory-optimization detail and is ABI-internal to import-list storage; correctness hinges on stable module-path ownership in the summary index and on declaration-vs-definition precedence (`addDefinition` overrides declarations). This is one of the highest-coupling headers in the set.
