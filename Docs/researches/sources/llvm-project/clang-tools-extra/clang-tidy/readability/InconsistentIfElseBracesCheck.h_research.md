# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/InconsistentIfElseBracesCheck.h

## Purpose
Declares the check that enforces consistent brace usage across `if`/`else` chains.

## Important APIs/Data Structures
`InconsistentIfElseBracesCheck` derives from `ClangTidyCheck` and declares private helpers `checkIfStmt` and `emitDiagnostic`. It uses `TK_IgnoreUnlessSpelledInSource` traversal.

## Control Flow
The constructor is inline and optionless. The implementation registers an `ifStmt` matcher, recurses through chains, and emits brace insertion diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h`, `clang/AST/ASTTypeTraits.h`, and `std::optional`.

## Integration Points
Implemented in the matching `.cpp`; registered under the readability module.

## Risks
The helper signatures expose source-location hinting; changes to brace utilities or matcher result contents must keep these aligned.

## Test/Build Signals
Build validates helper declarations and traversal override. Tests should verify source-spelled behavior and fix-it generation.
