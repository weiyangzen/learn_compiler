# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidCapturingLambdaCoroutinesCheck.h

## Purpose
Declares the C++20 check for capturing coroutine lambdas.

## Important APIs/data structures
Stores `AllowExplicitObjectParameters` and overrides matcher registration, diagnostics, option storage, and language support.

## Control flow
The constructor initializes the option used by the implementation to filter deducing-this lambdas.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by its implementation and the CppCoreGuidelines module.

## Risks
The option name/default are user-visible and should remain synchronized with documentation and tests.

## Test/build signals
Build validates class registration; tests should verify option serialization and C++20 support.

## Additional scope note
The stored option is tied to C++ explicit object parameter support; this keeps the interface prepared for newer coroutine/lambda forms while preserving the default conservative warning policy.
