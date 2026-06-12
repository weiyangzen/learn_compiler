# Research: sources/llvm-project/clang-tools-extra/clang-doc/ClangDoc.h

## Purpose

`ClangDoc.h` declares the clang-doc mapper frontend-action factory. It is the public entry point for code that wants to run clang-doc's AST mapper through Clang tooling.

## Important APIs/data structures

- `newMapperActionFactory(ClangDocContext CDCtx)` returns `std::unique_ptr<tooling::FrontendActionFactory>`.
- `ClangDocContext` supplies mapper configuration, diagnostics, execution context, and output options.

## Control flow

Callers create a `ClangDocContext`, pass it to `newMapperActionFactory()`, and then provide the returned factory to a `ClangTool` or equivalent tooling driver. The implementation constructs actions that create `MapASTVisitor` consumers.

## Dependencies

The header depends on `Representation.h` for `ClangDocContext` and `clang/Tooling/Tooling.h` for `FrontendActionFactory`.

## Integration points

It is included by the clang-doc command-line tool and implemented in `ClangDoc.cpp`. It isolates the rest of the tool from direct knowledge of `MapASTVisitor` and AST action internals.

## Risks

The context is passed by value, so ownership expectations for pointers and references stored inside `ClangDocContext` must be clear. Changes to mapper options should be reflected in the context type rather than this narrow factory API.

## Test/build signals

Build signals include downstream code being able to include this header and link the factory implementation. Functional signals are successful creation and execution of mapper actions over source files.
