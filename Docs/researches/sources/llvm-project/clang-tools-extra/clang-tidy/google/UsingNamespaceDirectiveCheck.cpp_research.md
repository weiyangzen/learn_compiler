# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/UsingNamespaceDirectiveCheck.cpp

## Purpose
Implements the Google build rule that rejects namespace using-directives except for standard user-defined literal namespaces.

## Important APIs/Data Structures
The important API is `UsingNamespaceDirectiveCheck::registerMatchers`, which binds `usingDirectiveDecl`, and `check`, which diagnoses explicit valid locations. `isStdLiteralsNamespace` recognizes `std::literals`, `std::*literals`, and nested literal namespaces.

## Control Flow
The matcher visits every using-directive declaration. `check()` exits for implicit directives or invalid locations, then calls the helper to exempt standard literal namespaces. All remaining directives receive a diagnostic instructing users to prefer using-declarations.

## Dependencies
Depends on Clang AST matchers and AST namespace declaration APIs. It uses `UsingDirectiveDecl`, `NamespaceDecl`, source locations, and the clang-tidy diagnostic API.

## Integration Points
Registered as the Google build namespace check in the Google module. It enforces the Google C++ style guide's `build/namespaces` policy and complements the misc anonymous-namespace check.

## Risks
The exemption logic is intentionally name-based and narrow; non-standard namespaces ending in `literals` still warn. The check has no fix-it, so remediation is manual and may require multiple using-declarations.

## Test/Build Signals
Build signal is compilation into the Google clang-tidy module. Tests should cover ordinary directives, implicit directives, `std::literals`, `std::chrono_literals`, and nested standard literal namespaces.
