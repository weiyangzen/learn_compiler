# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/UsingNamespaceDirectiveCheck.h

## Purpose
Declares the Google clang-tidy check class that detects forbidden namespace using-directives.

## Important APIs/Data Structures
The class `UsingNamespaceDirectiveCheck` derives from `ClangTidyCheck`, gates execution to C++, overrides matcher registration and match handling, and exposes the private static helper `isStdLiteralsNamespace`.

## Control Flow
The header sets the class shape used by the implementation: match using-directives, inspect each namespace, and emit diagnostics except for allowed standard literals namespaces.

## Dependencies
Depends on `../ClangTidyCheck.h` for the base class and Clang types used in virtual method signatures.

## Integration Points
Lives in `clang::tidy::google::build`, matching the documented check name `google-build-using-namespace` and cpplint-style namespace category.

## Risks
Future changes must preserve the `isLanguageVersionSupported` C++ gate because using-directives are only relevant for C++. Public API churn is low because module registration only needs the constructor inherited pattern.

## Test/Build Signals
Compiled through the Google clang-tidy module. Header-level behavior is verified through normal check tests that instantiate the class and run matcher dispatch.
