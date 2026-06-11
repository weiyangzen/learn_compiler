# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/BoundsUnsafe.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/BoundsUnsafe.h`
- Purpose: C fixture for bounds-safety APINotes import tests.
- Important symbols: functions named by expected bounds semantics: `asdf_counted`, `asdf_sized`, `asdf_ended`, `asdf_counted_indirect`, etc.
- Dependencies/integration: included by `bounds-safety.c`.
- Risks/study notes: declarations themselves have no bounds attributes yet; APINotes is expected to provide metadata.
