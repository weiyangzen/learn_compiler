# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-resolution.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-basic-resolution.cpp`
Purpose: large end-to-end resolution test for typed vs untyped allocation/deallocation selection. Important symbols: global typed operators `#3/#4/#7/#8/...`, classes `UntypedInclassNew*`, `InclassNew1`..`InclassNew9`, multiple base/subclass scenarios, concept-constrained templates, multidimensional array typed operators, and `ClassScopedTemplatePackStruct`. Dependencies/integration: combines standard operator new/delete lookup precedence with the C++26 typed-allocation extension, inheritance, virtual destructors, destroying delete, constructor cleanup, array element types, and constraints. Risks/study notes: this is the main behavioral spec for resolution order; if you need to understand which operator wins, this is the key file.
