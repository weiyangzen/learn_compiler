# Research: sources/llvm-project/clang-tools-extra/clang-doc/Mapper.h

## Purpose

`Mapper.h` declares `MapASTVisitor`, the clang-doc AST consumer/recursive visitor that maps Clang declarations into serialized documentation information.

## Important APIs/data structures

- `MapASTVisitor` derives from `clang::RecursiveASTVisitor<MapASTVisitor>` and `ASTConsumer`.
- Public callbacks include `HandleTranslationUnit()` plus `VisitNamespaceDecl()`, `VisitRecordDecl()`, `VisitEnumDecl()`, `VisitCXXMethodDecl()`, `VisitFunctionDecl()`, `VisitTypedefDecl()`, `VisitTypeAliasDecl()`, `VisitConceptDecl()`, and `VisitVarDecl()`.
- Private `mapDecl()` templates the common declaration mapping path.
- Helper methods collect line numbers, declaration locations, source files, and parsed full comments.
- `ClangDocContext CDCtx` stores mapper configuration and output/reporting handles.

## Control flow

The frontend action constructs this consumer for each translation unit. Clang calls `HandleTranslationUnit()`, which traverses the AST; recursive visitor callbacks then delegate to `mapDecl()` with definition semantics tailored to each declaration kind.

## Dependencies

The header depends on `Representation.h`, Clang `RecursiveASTVisitor`, comments namespace types, and Clang tooling namespace types.

## Integration points

It is included by `ClangDoc.cpp` to build AST actions and implemented by `Mapper.cpp`. It hands serialized information into `ClangDocContext::ECtx` through implementation code.

## Risks

Adding a new documentation-supported declaration kind requires adding a visitor declaration here and serializer support elsewhere. The class stores context by value, so pointer lifetimes inside `ClangDocContext` remain important. The mixed `ASTConsumer` and visitor inheritance means traversal behavior depends on `HandleTranslationUnit()` calling `TraverseDecl()`.

## Test/build signals

Build signals include visitor method signatures matching Clang AST node types. Test signals include AST traversal reaching every declared visitor, correct filtering in `mapDecl()`, and successful mapper action execution from `newMapperActionFactory()`.
