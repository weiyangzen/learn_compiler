# Research: sources/llvm-project/clang-tools-extra/clang-query/QuerySession.h

## Purpose
`QuerySession.h` defines the mutable state shared across clang-query commands.

## Important APIs and Data Structures
`QuerySession` stores an array reference to loaded `ASTUnit`s, output flags (`PrintOutput`, `DiagOutput`, `DetailedASTOutput`), behavior flags (`BindRoot`, `PrintMatcher`, `EnableProfile`, `Terminate`), traversal kind `TK`, and `NamedValues`.

## Control Flow
The constructor initializes defaults: diagnostic output on, print/detailed output off, root binding on, matcher printing/profile/terminate off, and traversal `TK_AsIs`.

## Dependencies
It depends on Clang AST type traits, dynamic matcher `VariantValue`, LLVM `ArrayRef`, and `StringMap`.

## Integration Points
`Query.cpp` mutates and reads this state while executing queries. `QueryParser.cpp` reads named values for matcher parsing and creates setting queries that point into session members.

## Risks
`ASTs` is an `ArrayRef` to externally owned `unique_ptr<ASTUnit>` storage, so the vector must outlive the session. Named values persist until overwritten or unlet.

## Test/Build Signals
Tests should assert default settings and mutation behavior for all `set`, `enable`, `disable`, `let`, `unlet`, and `quit` commands.
