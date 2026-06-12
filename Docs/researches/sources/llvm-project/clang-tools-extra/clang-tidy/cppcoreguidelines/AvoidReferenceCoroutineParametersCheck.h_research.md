# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/AvoidReferenceCoroutineParametersCheck.h

## Purpose
Declares the C++20 check for reference parameters in coroutines.

## Important APIs/data structures
The stateless class overrides matcher registration, diagnostics, and C++20 language support.

## Control flow
The implementation performs function matching and parameter iteration.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Included by the implementation and CppCoreGuidelines module.

## Risks
No options exist for allowing specific reference categories or attributes.

## Test/build signals
Build and module-registration tests should verify availability only in C++20 mode.

## Additional scope note
The C++20 gate is part of the functional contract because the implementation depends on coroutine body AST nodes, and the header keeps pre-coroutine language modes out of scope. The check exposes no options or fix-its, so its contract is intentionally simple: detect reference parameters in coroutine functions and report them consistently.
