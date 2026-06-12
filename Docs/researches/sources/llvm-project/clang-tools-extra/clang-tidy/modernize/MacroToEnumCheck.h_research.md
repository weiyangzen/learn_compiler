# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MacroToEnumCheck.h

## Purpose
Declares the macro-to-enum modernization check.

## Important APIs/data structures
Forward-declares `MacroToEnumCallbacks`. `MacroToEnumCheck` derives from `ClangTidyCheck`, overrides preprocessor callback registration, matcher registration, and checking, and stores `MacroToEnumCallbacks *PPCallback`.

## Control flow
The implementation installs a callback that owns macro candidate state; AST `check` calls back into it to invalidate ranges containing top-level declarations.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
The raw callback pointer links AST and preprocessor phases. The check is registered in the modernize module.

## Risks
`PPCallback` lifetime must remain valid for the clang-tidy check's AST callbacks. It is set during preprocessor registration before matcher callbacks rely on it.

## Test/build signals
Build validates callback override signatures. Tests should cover combined preprocessor and AST invalidation behavior.
