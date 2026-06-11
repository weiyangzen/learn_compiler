# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-5.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-consistency-5.h`
Tests macro-based suppression of `-Wnullability-completeness` via `_Pragma` around a type token. `SUPPRESS_NULLABILITY_WARNING(Type)` is the important symbol; the file proves suppression is local and normal warnings resume afterward.
