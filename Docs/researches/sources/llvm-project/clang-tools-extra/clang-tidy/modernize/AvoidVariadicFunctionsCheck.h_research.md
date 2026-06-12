# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidVariadicFunctionsCheck.h

## Purpose
Declares the C++ variadic-function modernization check.

## Important APIs/data structures
`AvoidVariadicFunctionsCheck` derives from `ClangTidyCheck`, has an inline constructor, gates support to C++, and overrides `registerMatchers` and `check`.

## Control flow
The implementation matches only variadic function definitions outside extern C linkage and reports them.

## Dependencies
Depends on `../ClangTidyCheck.h`.

## Integration points
Registered by the modernize module as a diagnostic-only check.

## Risks
No options are available to tune exclusions beyond the built-in extern C filter.

## Test/build signals
Build verifies method overrides. Tests should confirm the language gate and definition-only behavior.
