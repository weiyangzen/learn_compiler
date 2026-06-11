# Research: sources/llvm-project/clang/test/APINotes/bounds-safety.c

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/bounds-safety.c`
- Purpose: regression test that APINotes bounds-safety metadata is imported into the AST/module surface.
- Important symbols/config: `RUN` lines build with modules/APINotes and dump filtered AST; `CHECK` lines inspect imported signatures/parameter types for `BoundsUnsafe.h`.
- Dependencies/integration: includes `BoundsUnsafe.h`; depends on APINotes modules machinery rather than source attributes.
- Risks/study notes: file explicitly documents an upstream gap: bounds annotations are stored in APINotes but not yet surfaced as function-signature attributes.
