# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MisleadingCaptureDefaultByValueCheck.h

## Purpose
Declares the C++11 check for misleading by-value lambda capture defaults with `this`.

## Important APIs/data structures
The class overrides matcher registration, diagnostics, and C++11 language support.

## Control flow
The implementation performs lambda matching and fix-it creation; the header has no persistent options.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and CppCoreGuidelines module registration.

## Risks
No options exist to disable fix-its or alter capture policy.

## Test/build signals
Build and tests should verify availability in C++11 and later.

## Additional scope note
The C++11 gate and stateless API show this is a source-rewrite-oriented lambda check; all capture-list reconstruction is kept in the implementation. Because the header has no options, any future tuning for fix-it aggressiveness or capture forms would require extending this interface and updating module docs.
