# Research: sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/Headers/FrameworkWithActualPrivateModule.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Frameworks/FrameworkWithActualPrivateModule.framework/Headers/FrameworkWithActualPrivateModule.h`
- Purpose: public header fixture for a framework with a real private module.
- Important symbols: exported global `FrameworkWithActualPrivateModule`.
- Dependencies/integration: paired with the private header in case-sensitivity/private-APINotes tests.
- Risks/study notes: intentionally tiny; the framework/module layout is the thing under test.
