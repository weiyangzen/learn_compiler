# Research: sources/llvm-project/clang/test/SemaCXX/attr-gsl-owner-pointer.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-gsl-owner-pointer.cpp`
Purpose: semantic and AST-dump coverage for explicit `[[gsl::Owner]]` / `[[gsl::Pointer]]` attributes: valid targets, conflicts, duplicate merges, bad type arguments, forward declarations, and template specializations. Important symbols are `BothOwnerPointer`, `AddConflictLater`, `OwnerMissingParameter`, `APointer`, and `ForwardDeclared<T>`. Integration role is attribute argument typing and conflict merging.
