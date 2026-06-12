# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/IncludeOrderCheck.h

## Purpose
Declares the LLVM include-order clang-tidy check.

## Important APIs/Data Structures
`IncludeOrderCheck` derives from `ClangTidyCheck` and overrides `registerPPCallbacks`. It does not use AST matchers or a `check()` callback.

## Control Flow
The class lifecycle is preprocessor-centric: clang-tidy instantiates the check, asks it to register PP callbacks, and the callback owns collection and diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h` for the base type and `SourceManager`/`Preprocessor` callback signatures.

## Integration Points
Registered by the LLVM module under `llvm-include-order`. The implementation supplies the callback class that is hidden from the header.

## Risks
Because all behavior is behind PP callbacks, disabling callback registration would make the check inert without compile errors in matcher code.

## Test/Build Signals
Build signal is successful compilation of the LLVM module. Tests should run the check on files with include directives rather than relying on AST-only inputs.
