# Research: sources/llvm-project/clang/test/Sema/attr-availability-ios-aligned-versions.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-availability-ios-aligned-versions.c`
Purpose: checks newer iOS version-alignment/remapping behavior for strict and non-strict availability, app-extension variants, redeclaration mismatches, and `__builtin_available` flow sensitivity. Important symbols are `fNew*`, `fDep`, `fObs`, `fAppExt`, `fMatchErr`, `fNew2/3`, `evenNewer`, and the two test functions. Dependencies are iOS deployment targets 18/26 and optional `-fapplication-extension`. Integration role: regression coverage for version-bump alignment and diagnostic wording when old symbolic versions are remapped to current major versions. Risks/study notes: this file distinguishes strict errors from ordinary partial-availability warnings.
