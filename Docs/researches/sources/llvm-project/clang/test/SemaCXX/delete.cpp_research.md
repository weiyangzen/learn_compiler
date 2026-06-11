# Research: sources/llvm-project/clang/test/SemaCXX/delete.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/delete.cpp`
Purpose: broad delete/new-form mismatch suite, including arrays, members, constructors, macros, inheritance, PCH, and fix-it generation. Important symbols include `MemberCheck::S`, `MatchingNewIsOK`, `CantProve_MissingCtorDefinition`, `InitList`, `NonMemberCheck`, `MissingInitializer`, plus optional inclusion of `delete-mismatch.h`. Integration role: validates Clang’s dataflow-like tracking of allocation provenance across constructors, fields, and serialized ASTs; risk is false positives/negatives when provenance is partial or path-sensitive.
