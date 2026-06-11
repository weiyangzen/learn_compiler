# Research: sources/llvm-project/clang/test/Modules/hidden-names.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/hidden-names.cpp`
Purpose/role: checks that importing a visible header and `using namespace NS` does not break local anonymous-namespace declarations. Important symbols/configuration: includes `visible.h`, uses `NS`, declares local anonymous `struct X` and defines `void X::f()`. Dependencies/integration: depends on `%S/Inputs/hidden-names` through implicit module maps. Risks/study notes: good study case for name hiding and how imported namespaces interact with TU-local entities.
