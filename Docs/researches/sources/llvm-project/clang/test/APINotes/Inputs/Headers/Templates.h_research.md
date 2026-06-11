# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/Templates.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/Templates.h`
- Purpose: C++ template fixture for APINotes on templates and specializations.
- Important symbols: `Box<T>`, aliases `FloatBox`/`IntBox`, primary/specialized `MoveOnly<T>`, `MoveOnlyBox`.
- Dependencies/integration: included by `templates.cpp`.
- Risks/study notes: explicit specialization of `MoveOnly<float>` is important because tests check attribute propagation without duplication across primary and specializations.
