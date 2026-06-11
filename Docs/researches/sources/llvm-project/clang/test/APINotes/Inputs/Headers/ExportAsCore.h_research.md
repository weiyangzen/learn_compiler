# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAsCore.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAsCore.h`
- Purpose: defines a concrete symbol for export-as testing.
- Important symbols: `static int globalInt = 123;`.
- Dependencies/integration: included by `ExportAs.h`; APINotes overlay makes `globalInt` unavailable in tests.
- Risks/study notes: `static` gives TU-local storage, which can matter for importer/source-origin reporting.
