# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StaticDefinitionInAnonymousNamespaceCheck.h

## Purpose
Declares the check for redundant `static` definitions in anonymous namespaces.

## Important APIs/Data Structures
`StaticDefinitionInAnonymousNamespaceCheck` derives from `ClangTidyCheck`, supports C++ only, overrides matcher registration and checking, and uses source-spelled traversal.

## Control Flow
The implementation matches static definitions in anonymous namespaces and removes the redundant `static` token.

## Dependencies
Includes the clang-tidy base check header.

## Integration Points
Registered as `readability-static-definition-in-anonymous-namespace`.

## Risks
No options are exposed; safety relies on matcher restrictions and macro checks.

## Test/Build Signals
Build validates the class contract. Tests should confirm C++ gating and namespace-scope filtering.
