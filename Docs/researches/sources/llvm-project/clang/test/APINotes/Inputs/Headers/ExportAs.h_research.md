# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAs.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/ExportAs.h`
- Purpose: umbrella header that forwards to `ExportAsCore.h`.
- Important symbols: single `#include`.
- Dependencies/integration: used to test APINotes attached to the re-exported underlying module/header.
- Risks/study notes: important because imported declaration origin should still be `ExportAsCore`.
