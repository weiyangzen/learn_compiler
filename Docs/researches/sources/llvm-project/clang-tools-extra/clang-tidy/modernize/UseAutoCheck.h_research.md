# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseAutoCheck.h

## Purpose
Declares the `UseAutoCheck` clang-tidy check.

## Important APIs/Data Structures
The class stores `MinTypeNameLength` and `RemoveStars`. It declares private helper methods `replaceIterators` and `replaceExpr` in addition to the standard clang-tidy overrides.

## Control Flow
Enabled for C++11 and later, the class registers matchers and dispatches fixes through helper methods based on the bound declaration kind.

## Dependencies
Includes `../ClangTidyCheck.h`; implementation supplies AST-specific types like `DeclStmt`, `ASTContext`, and `QualType`.

## Integration Points
Registered as `modernize-use-auto`. Options are serialized by `storeOptions`.

## Risks
The helper method declarations expose that this check handles multiple semantic cases; changes to matcher binding IDs in the implementation must stay aligned with these dispatch helpers.

## Test/Build Signals
Build validates helper signatures and override declarations. Option tests should cover both stored options.
