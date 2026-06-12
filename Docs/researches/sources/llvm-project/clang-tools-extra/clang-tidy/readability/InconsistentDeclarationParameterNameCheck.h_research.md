# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/InconsistentDeclarationParameterNameCheck.h

## Purpose
Declares the check that detects inconsistent parameter names across function declarations and definitions.

## Important APIs/Data Structures
`InconsistentDeclarationParameterNameCheck` derives from `ClangTidyCheck`. It stores a `DenseSet<const FunctionDecl *>` of visited redeclarations plus `IgnoreMacros` and `Strict` options. It overrides option storage, matcher registration, checking, and source-spelled traversal.

## Control Flow
The inline constructor initializes option defaults. The implementation uses `markRedeclarationsAsVisited` to prevent duplicate diagnostics while walking redeclaration chains.

## Dependencies
Depends on `../ClangTidyCheck.h` and LLVM `DenseSet`.

## Integration Points
Implemented in the `.cpp` file and exposed through the readability module.

## Risks
The visited set is translation-unit state; incorrect insertion could suppress or duplicate diagnostics. Option defaults in the inline constructor must remain consistent with documentation.

## Test/Build Signals
Build verifies overrides and inline construction. Tests should cover option serialization and duplicate-suppression behavior.
