# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledSelfAssignmentCheck.h

## Purpose
Declares the C++ check for copy assignment operators that may mishandle `x = x`.

## Important APIs/data structures
Stores `WarnOnlyIfThisHasSuspiciousField`, overrides language support, option storage, matcher registration, and diagnostics.

## Control flow
The constructor loads the option consumed by the implementation to decide whether the declaring class must contain pointer-like or array fields.

## Dependencies
Depends on clang-tidy base APIs and C++ language options.

## Integration points
Included by its `.cpp` and by the listed CERT module registration for `cert-oop54-cpp`.

## Risks
The option name/default is part of compatibility, especially because CERT overrides the default in `CERTTidyModule.cpp`.

## Test/build signals
Build should cover both native and CERT inclusion paths; tests should verify option serialization.

## Additional scope note
The single stored option is central because it changes the blast radius from suspicious resource-owning classes to every matched copy assignment operator, and CERT registration deliberately overrides it.
