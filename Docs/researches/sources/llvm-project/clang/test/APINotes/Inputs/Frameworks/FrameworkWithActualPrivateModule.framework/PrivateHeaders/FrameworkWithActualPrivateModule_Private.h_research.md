# Research: sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/PrivateHeaders/FrameworkWithActualPrivateModule_Private.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/PrivateHeaders/FrameworkWithActualPrivateModule_Private.h`
- Purpose: private framework header fixture.
- Important symbols: includes the public header, declares `FrameworkWithActualPrivateModule_Private`.
- Dependencies/integration: validates private module/header/APINotes resolution.
- Risks/study notes: inclusion of the public header makes this a real layered private-header case rather than a standalone symbol source.
