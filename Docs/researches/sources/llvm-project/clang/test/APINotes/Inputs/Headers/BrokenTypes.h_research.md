# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/BrokenTypes.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/BrokenTypes.h`
- Purpose: broken-types fixture.
- Important symbols: pointer-taking function `break_me_function`, variable `break_me_variable`.
- Dependencies/integration: likely paired with APINotes that deliberately mismatch types.
- Risks/study notes: plain declarations isolate APINotes schema/type errors.
