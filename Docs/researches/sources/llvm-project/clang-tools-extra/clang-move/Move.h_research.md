# Research: sources/llvm-project/clang-tools-extra/clang-move/Move.h

## Purpose
`Move.h` declares the public library surface for moving declarations between old and new header/source files.

## Important APIs and Data Structures
It defines `DeclarationReporter`, `MoveDefinitionSpec`, `ClangMoveContext`, `ClangMoveTool`, `ClangMoveAction`, and `ClangMoveActionFactory`. Major state includes moved/removed declarations, include lists, helper declarations, old-header include ranges, file-to-FileID mapping, and a helper declaration graph builder.

## Control Flow
`ClangMoveTool` registers AST matchers, records matches through `run`, captures includes through preprocessing callbacks, and performs final replacement generation in `onEndOfTranslationUnit`. The frontend action wires matchers into Clang's AST consumer.

## Dependencies
It depends on `HelperDeclRefGraph`, Clang AST matchers/frontend/tooling replacements, LLVM pointer sets/string maps/string refs, and STL containers.

## Integration Points
`ClangMove.cpp` constructs `MoveDefinitionSpec` from CLI options, creates `ClangMoveContext`, and runs `ClangMoveActionFactory` through `RefactoringTool`.

## Risks
The context stores a reference to the tool replacement map and raw reporter/context pointers, so lifetimes must be external and stable. The tool supports a defined subset of declarations and helper patterns.

## Test/Build Signals
Tests should cover moving classes, functions, variables, type aliases, enums, forward declarations, includes, dump-decls output, and move-all behavior when all supported old-header declarations are moved.
