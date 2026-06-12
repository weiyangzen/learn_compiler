# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/DeprecatedHeadersCheck.h

## Purpose
Declares the C header modernization check.

## Important APIs/data structures
`DeprecatedHeadersCheck` derives from `ClangTidyCheck`, gates support to C++, and overrides option storage, preprocessor callback registration, matcher registration, translation-unit cleanup, and checking. `IncludeMarker` stores replacement header text, original file name, replacement range, and diagnostic location.

## Control flow
The implementation records candidate includes during preprocessing, then uses an AST pass to remove candidates protected by extern C blocks before emitting diagnostics.

## Dependencies
Depends on clang-tidy base APIs and standard `std::vector`.

## Integration points
`IncludesToBeProcessed` is shared between PP callbacks and AST checking. `CheckHeaderFile` controls whether non-main-file includes are diagnosed.

## Risks
Because `IncludeMarker` stores `StringRef`, referenced strings must remain valid for the callback/check lifetime.

## Test/build signals
Tests should validate option persistence and that the vector is cleared at end of translation unit.
