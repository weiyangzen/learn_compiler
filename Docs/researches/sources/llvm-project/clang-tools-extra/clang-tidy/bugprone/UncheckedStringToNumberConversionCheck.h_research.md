# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UncheckedStringToNumberConversionCheck.h

## Purpose
Declares the check that rejects unchecked string-to-number conversions.

## Important APIs/data structures
`UncheckedStringToNumberConversionCheck` derives from `ClangTidyCheck`, overrides matcher registration and diagnostics, and supports C++ or C99.

## Control flow
The header provides a stateless check object; all classification and diagnostic behavior is implemented in the paired `.cpp`.

## Dependencies
Depends on `../ClangTidyCheck.h` and clang language options.

## Integration points
Included by both the implementation and the listed CERT module for `cert-err34-c` registration.

## Risks
Any expansion of configurable replacements or language support would need new state here, since the current class has no options.

## Test/build signals
Header build is covered by the implementation and CERT module; check tests need C and C++ compile modes.
