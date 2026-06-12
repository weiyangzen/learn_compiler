# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnusedLocalNonTrivialVariableCheck.h

## Purpose
Declares the check for unused local variables whose non-trivial type makes discarding construction suspicious.

## Important APIs/data structures
Stores include/exclude type regex lists, overrides options, matcher registration, diagnostics, language support, and traversal kind.

## Control flow
Construction initializes the type filters consumed by implementation matchers.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by its implementation; registration is not in the listed files.

## Risks
Option defaults and regex semantics are important compatibility points because they define which standard types are diagnosed.

## Test/build signals
Compile signal is the implementation include; behavior signal is option-sensitive clang-tidy tests.

## Additional scope note
The include/exclude vectors are the check policy, so tests should treat the header options as part of the public contract rather than incidental implementation details.
