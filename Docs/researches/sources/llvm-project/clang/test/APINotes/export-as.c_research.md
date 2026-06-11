# Research: sources/llvm-project/clang/test/APINotes/export-as.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/export-as.c`
- Purpose: verifies APINotes attached to a re-exported/underlying header still affect the imported declaration.
- Important symbols/config: module build with `ExportAs.h`; AST dump filtered to `globalInt`; `CHECK` expects origin `ExportAsCore` and injected `UnavailableAttr`.
- Dependencies/integration: relies on `ExportAs.h` -> `ExportAsCore.h`.
- Risks/study notes: useful for tracing module-origin bookkeeping under APINotes overlays.
