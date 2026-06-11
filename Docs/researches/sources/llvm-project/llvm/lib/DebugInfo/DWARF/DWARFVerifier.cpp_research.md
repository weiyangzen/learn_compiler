# Research: sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFVerifier.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/DWARF/DWARFVerifier.cpp`
- Purpose: core DWARF consistency checker for `.debug_info`, `.debug_abbrev`, `.debug_line`, `.debug_names`, Apple accelerator tables, string-offset tables, and various DIE/range/reference invariants.
- Important symbols: `DWARFVerifier`, nested `DieRangeInfo`, `verifyUnitHeader`, `verifyUnitContents`, `verifyDieRanges`, `verifyDebugInfoAttribute`, `verifyDebugInfoForm`, `verifyDebugNames*`, `verifyDebugStrOffsets`, and `OutputCategoryAggregator`.
- Dependencies: high-level DWARF model types (`DWARFContext`, `DWARFUnit`, `DWARFDie`, `DWARFDebugLine`, `DWARFDebugNames`, `DWARFExpression`), `DataExtractor`/`DWARFDataExtractor`, `IntervalMap`, `Parallel`, JSON/file output, and colorized diagnostics.
- Integration role: this is the semantic validation layer over parsed DWARF; it relies on parser APIs to extract DIEs/tables and reports categorized failures, optionally aggregated or serialized as JSON.
- Risks: concurrency requires careful locking only around shared error aggregation; some code paths intentionally suppress/consume parser errors for DWO/object-file cases, so detail can be lost. A visible typo/logic smell exists in the `DW_AT_call_line`/`DW_AT_decl_line` error-category strings, and `verifyNameIndexEntries` dereferences a `CUOffsetsToDUMap.find()` result without an explicit end-check.
- Study notes: range logic is split cleanly into “intra-DIE overlap”, “sibling overlap”, and “parent containment”; `.debug_names` verification is the most complex path because it spans split DWARF, foreign TUs, hash-table integrity, and completeness checks.
