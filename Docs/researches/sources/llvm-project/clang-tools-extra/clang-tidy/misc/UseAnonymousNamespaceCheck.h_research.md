# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UseAnonymousNamespaceCheck.h

## Purpose
Declares the check that recommends anonymous namespaces over namespace-scope `static` declarations in C++ source files.

## Important APIs/Data Structures
`UseAnonymousNamespaceCheck` derives from `ClangTidyCheck`, gates to C++, and overrides matcher registration and `check`.

## Control Flow
The implementation registers function and variable matchers and reports matched namespace-scope static declarations.

## Dependencies
Includes clang-tidy base APIs.

## Integration Points
Registered as `misc-use-anonymous-namespace` in the misc module.

## Risks
No options are declared directly; header/source classification relies on inherited file extension settings.

## Test/Build Signals
Tests should verify C++ gating and header-extension behavior.
