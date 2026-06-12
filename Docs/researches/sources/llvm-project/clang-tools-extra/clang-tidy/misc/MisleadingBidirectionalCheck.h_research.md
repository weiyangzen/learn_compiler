# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/MisleadingBidirectionalCheck.h

## Purpose
Declares the clang-tidy check for misleading bidirectional Unicode sequences.

## Important APIs/Data Structures
`MisleadingBidirectionalCheck` derives from `ClangTidyCheck`, owns a `unique_ptr` to an internal comment handler, and overrides PP callback registration, matcher registration, and `check`.

## Control Flow
The class installs a comment handler during preprocessing and matches string literals during AST traversal. The destructor is out-of-line because the handler class is incomplete in the header.

## Dependencies
Includes clang-tidy base APIs; implementation provides preprocessor, lexer, and UTF scanning dependencies.

## Integration Points
Registered by the misc module as `misc-misleading-bidirectional`.

## Risks
Correct handler lifetime is important because the preprocessor stores the raw handler pointer. The incomplete nested class requires the out-of-line destructor.

## Test/Build Signals
Build should verify the nested handler ownership model. Tests should ensure diagnostics fire from both comments and string literals.
