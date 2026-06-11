# Research: sources/llvm-project/clang/unittests/AST/ASTImporterODRStrategiesTest.cpp

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterODRStrategiesTest.cpp`
- Purpose: parameterized tests for ASTImporter behavior under ODR conflicts, comparing `Liberal` versus `Conservative` handling.
- Important symbols: descriptor structs define matching decl kinds plus conflicting/nonconflicting source snippets; `ODRViolation<TypeParam, ODRHandlingParam>` sets fixture-wide `ODRHandling` and provides reusable scenario methods; result checkers `CheckImportedAsNew`, `CheckImportNameConflict`, and `CheckImportFoundExisting` encode expected importer outcomes.
- Dependencies: `ASTImporterFixtures.h`, AST importer error type `ASTImportError`, gtest parameterization and uninstantiated-test allowances.
- Integration role: documents and enforces importer policy decisions: when conflicting entities become separate nodes, when they produce `NameConflict`, and where specialization/template behavior is always conservative or effectively outside ODR strategy control.
- Risks: several tests are disabled or uninstantiated (`VarTemplate*`, Windows function cases), so coverage is intentionally incomplete; descriptor API relies on some members existing only for certain type params, which is managed by selective test instantiation rather than type-safe abstraction.
- Study notes: comments are part of the design signal here, especially around why class/var template specializations are always conservative and why function template specializations cannot express certain structural conflicts.
