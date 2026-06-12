# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/TodoCommentCheck.h

## Purpose
Provides implementation for `TodoCommentCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `TodoCommentCheck`, `TodoCommentHandler`.

## Control Flow
Clang-tidy calls `storeOptions`, `registerPPCallbacks` during the check lifecycle; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `"../ClangTidyCheck.h"`; namespace context `clang::tidy::google::readability`; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
source comments identify known incomplete behavior.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; preprocessor callback tests using macro/comment input.
