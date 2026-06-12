# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidSetjmpLongjmpCheck.h

## Purpose
Declares the check that rejects `setjmp` and `longjmp` usage in C++ code.

## Important APIs/data structures
`AvoidSetjmpLongjmpCheck` derives from `ClangTidyCheck`, has an inline constructor, gates support to `LangOpts.CPlusPlus`, and overrides AST matcher registration, checking, and preprocessor callback registration.

## Control flow
The implementation installs preprocessor handling for `setjmp` macros and AST handling for function calls.

## Dependencies
Depends on the clang-tidy base class and forward-declared preprocessor interfaces through virtual methods.

## Integration points
Modernize module registration enables the check. It has no user options or fix-it API.

## Risks
Any change to language support should consider that the diagnostic text recommends C++ exceptions.

## Test/build signals
Header build verifies callback override signatures. Tests should confirm the check is not active in non-C++ modes.
