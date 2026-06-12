# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UndelegatedConstructorCheck.h

## Purpose
Declares a C++11 check for constructor calls written in a constructor body that actually create temporaries.

## Important APIs/data structures
The class derives from `ClangTidyCheck`, gates on `LangOpts.CPlusPlus11`, and overrides matcher registration and diagnostics.

## Control flow
The object has no persistent state; the implementation supplies all AST matching and reporting.

## Dependencies
Depends on `../ClangTidyCheck.h` and C++ language option inspection.

## Integration points
Included by the paired implementation and expected to be registered by a clang-tidy module outside this listed subset.

## Risks
The check's semantics are fixed by the implementation; the header does not expose options for suppressing base-class or template behavior.

## Test/build signals
Build coverage comes from the `.cpp`; test signals should use C++11-or-newer modes.
