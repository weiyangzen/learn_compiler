# Research: sources/llvm-project/clang/include/clang/InstallAPI/FrontendRecords.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/InstallAPI/FrontendRecords.h`
- Purpose: frontend-side record slice that pairs Mach-O text API records with source/availability metadata.
- Important symbols: `FrontendAttrs` and `FrontendRecordsSlice`, with adders for globals, ObjC interfaces/categories/ivars and an internal `DenseMap<Record*, FrontendAttrs>`.
- Dependencies/integration/risk/study notes: this extends LLVM’s `RecordsSlice` with AST provenance needed for diagnostics and verification. It is a key adapter between AST traversal and binary/text-api validation.
