# Research: sources/llvm-project/clang-tools-extra/clang-doc/ClangDoc.cpp

## Purpose

`ClangDoc.cpp` implements the frontend-action factory used by clang-doc to run the AST mapper over source files. It connects Clang tooling's action lifecycle to `MapASTVisitor`.

## Important APIs/data structures

- `MapperActionFactory` derives from `tooling::FrontendActionFactory` and stores a `ClangDocContext`.
- `MapperActionFactory::create()` returns a `ClangDocAction`.
- `ClangDocAction` derives from `clang::ASTFrontendAction`.
- `CreateASTConsumer()` creates a `MapASTVisitor` with the compiler AST context and clang-doc context.
- `newMapperActionFactory()` is the exported factory function.

## Control flow

Clients call `newMapperActionFactory(CDCtx)`. The returned factory creates a frontend action for each translation unit. Each action creates `MapASTVisitor` as the AST consumer, and Clang invokes that consumer during parsing to traverse declarations and report serialized mapper results.

## Dependencies

The file depends on `ClangDoc.h`, `Mapper.h`, `Representation.h`, Clang AST consumers, frontend actions, compiler instances, and Clang tooling factory interfaces.

## Integration points

This is the bridge between the clang-doc command-line tool's `ClangTool` execution and the mapper implementation. `MapASTVisitor` writes results to `CDCtx.ECtx`, so the context passed here must carry diagnostics, execution context, source root, and options.

## Risks

`ClangDocContext` is copied into the factory and each action; pointer members inside the context must remain valid for the action run. The factory assumes `MapASTVisitor` can be constructed from the current compiler AST context and reused only for a single translation unit.

## Test/build signals

Build signals include successful linkage of `newMapperActionFactory()` and `MapASTVisitor`. Integration tests should verify that running clang-doc over a compile database produces mapper key-value results for each translation unit.
