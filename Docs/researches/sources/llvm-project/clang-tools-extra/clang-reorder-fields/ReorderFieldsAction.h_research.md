# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/ReorderFieldsAction.h

## Purpose
The header declares `ReorderFieldsAction`, the library entry point for creating an AST consumer that records field-reordering replacements.

## Important APIs and Data Structures
`ReorderFieldsAction` stores a target `RecordName`, desired field-order strings, and a reference to a file-to-`tooling::Replacements` map. Its public method is `newASTConsumer()`.

## Control Flow
The class is a small configuration holder. Construction captures CLI/library inputs, copy is disabled, and `newASTConsumer` instantiates the implementation consumer.

## Dependencies
It depends on Clang `tooling::Refactoring` for the replacements map and forward-declares `ASTConsumer`.

## Integration Points
`ClangReorderFields.cpp` creates this action and wraps it in `tooling::newFrontendActionFactory`.

## Risks
The replacements map is externally owned and must outlive the action and consumer. Desired field names are held by `ArrayRef`, so backing storage must remain valid.

## Test/Build Signals
Tests should instantiate the action with stable vectors and replacement maps, then run through a tooling action to verify replacements are produced.
