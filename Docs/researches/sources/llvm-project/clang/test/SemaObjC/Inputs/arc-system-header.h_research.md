# Research: sources/llvm-project/clang/test/SemaObjC/Inputs/arc-system-header.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjC/Inputs/arc-system-header.h`
ObjC ARC system-header helper containing casts, fields, structs, and properties that would otherwise provoke ownership diagnostics. Its purpose is to supply “system header” context for ARC tests so warning suppression/compat paths can be verified. Risk: many constructs are intentionally unsafe-looking.
