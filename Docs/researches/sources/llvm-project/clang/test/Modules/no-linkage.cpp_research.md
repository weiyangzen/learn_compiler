# Research: sources/llvm-project/clang/test/Modules/no-linkage.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-linkage.cpp`
Purpose/role: tests ambiguity handling for imported declarations with no linkage colliding with TU-local declarations. Important symbols/configuration: local candidates `NS`, `Typedef`, `AliasDecl`, `UsingDecl`, `RealNS`, `Struct`, `Variable`, `AnotherNS`, `Enumerator`, `Overloads`; after including `decls.h`, every use becomes ambiguous. Dependencies/integration: `%S/Inputs/no-linkage/module.modulemap` and `decls.h`, with local submodule visibility. Risks/study notes: demonstrates that no-linkage entities do not merge and can still collide in lookup.
