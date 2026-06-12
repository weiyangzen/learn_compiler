# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnsafeFunctionsCheck.h

## Purpose
Declares the unsafe-function check and its configurable function-entry representation.

## Important APIs/data structures
Exposes `CheckedFunction` with name, regex matcher, replacement, and reason; stores custom/default/additional options plus preprocessor and Annex K cache state.

## Control flow
The class participates in matcher callbacks and preprocessor lifecycle callbacks so the implementation can decide whether Annex K alternatives are available.

## Dependencies
Depends on `ClangTidyCheck.h`, tidy matcher utilities, and `<optional>`.

## Integration points
Included by the implementation and listed CERT module aliases.

## Risks
The check holds a raw `Preprocessor *` that must be cleared at end of TU, and option serialization must match parser expectations.

## Test/build signals
Build coverage should include PP callback overrides; tests should verify options and CERT registrations using the same class.
