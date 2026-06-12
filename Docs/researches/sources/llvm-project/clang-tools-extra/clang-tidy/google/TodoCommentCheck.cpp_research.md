# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/TodoCommentCheck.cpp

## Purpose
Provides implementation for `TodoCommentCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `StyleKind`, `TodoCommentCheck`, `TodoCommentHandler`, `OptionEnumMapping`, `TodoCommentCheck::TodoCommentCheck`, `TodoCommentCheck::registerPPCallbacks`, `TodoCommentCheck::storeOptions`; options: `Style`; diagnostics include: `missing username/bug in TODO`; `missing details in TODO`.

## Control Flow
Clang-tidy calls `storeOptions`, `registerPPCallbacks` during the check lifecycle; diagnostics may attach fix-it edits; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `"TodoCommentCheck.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Preprocessor.h"`, `<optional>`; namespace context `clang::tidy`, `google::readability`, `clang::tidy::google::readability`; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Compiled with the paired header `TodoCommentCheck.h` and registered through the owning `google` clang-tidy module. Option names here are user-visible clang-tidy configuration keys.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; source comments identify known incomplete behavior.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; option round-trip and behavior tests for `Style`; fix-it output checks, including macro/no-fix cases; preprocessor callback tests using macro/comment input.
