# Research: sources/llvm-project/clang/include/clang/AST/TypeLocNodes.def

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeLocNodes.def`
Purpose: X-macro registry for all `TypeLoc` node classes.

Important symbols/configuration:
- Defines expansion hooks `TYPELOC`, `UNQUAL_TYPELOC`, and `ABSTRACT_TYPELOC`.
- Inserts `TYPELOC(Qualified, TypeLoc)` manually, then maps `TypeNodes.inc` type classes into `...Loc` names.

Dependencies/integration:
- Included by `TypeLoc.h` for forward declarations and by `TypeLocVisitor.h` for switch generation.
- Tied directly to `clang/AST/TypeNodes.inc`; the two files must stay structurally consistent.

Risks:
- Any mismatch between `Type` node taxonomy and `TypeLoc` taxonomy breaks generated switches and casts.
- Because this is macro-driven, errors often surface far from the source edit site.

Study notes:
- This file is metadata, not implementation; its main value is understanding how Clang keeps `Type` and `TypeLoc` families synchronized.
