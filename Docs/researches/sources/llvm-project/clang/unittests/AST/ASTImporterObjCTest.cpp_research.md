# Research: sources/llvm-project/clang/unittests/AST/ASTImporterObjCTest.cpp

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterObjCTest.cpp`
- Purpose: ASTImporter regression tests for Objective-C / Objective-C++ declarations.
- Important symbols: fixture `ImportObjCDecl`; tests check imported methods still have implicit `self`, properties with the same spelling but different class/instance kind import correctly, and `ObjCTypeParamDecl` imports successfully.
- Dependencies: `clang/AST/DeclContextInternals.h`, AST matchers, gtest, `ASTImporterFixtures.h`; parameterized over `-fno-objc-arc` and `-fobjc-arc`.
- Integration role: covers ObjC-specific importer semantics that differ from C++ decl import, especially synthesized accessor/property relationships and implicit method parameters.
- Risks: coverage is narrow and focused on a few ObjC edge cases; matcher selection uses `FirstDeclMatcher`/`LastDeclMatcher`, so it assumes stable decl ordering in imported ObjC ASTs.
- Study notes: the property conflict test is especially relevant because it verifies not just import success but preserved bidirectional links between properties and synthesized getter/setter methods.
