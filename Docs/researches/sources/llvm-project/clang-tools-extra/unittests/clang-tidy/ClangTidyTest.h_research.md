# Research: sources/llvm-project/clang-tools-extra/unittests/clang-tidy/ClangTidyTest.h

## Purpose

This header provides a compact test harness for clang-tidy unit tests. It lets tests instantiate one or more clang-tidy checks, run them over in-memory source code, collect diagnostics, apply the first fix-it set, and compare rewritten code.

## Important APIs and Data Structures

- `CheckFactory<...>` recursively creates `ClangTidyCheck` instances named `test-check-N`.
- `TestClangTidyAction<...>` is an `ASTFrontendAction` that initializes `ClangTidyContext`, creates checks after compiler state is ready, registers matchers and preprocessor callbacks, and returns a `MatchFinder` consumer.
- `runCheckOnCode<CheckTypes...>` builds command-line args, virtual files, diagnostics, context, checks, and a `ToolInvocation`.
- `EXPECT_NO_CHANGES(Check, Code)` is a convenience macro around `runCheckOnCode`.

## Control Flow

`runCheckOnCode` constructs options with all checks enabled, creates a `ClangTidyContext` and diagnostic consumer, builds clang arguments from filename extension and extra args, creates an in-memory file system, adds the main file and optional include files, runs `ToolInvocation`, collects diagnostics, selects first fix-its, accumulates replacements, applies replacements to the original code, and returns the rewritten text. If requested, diagnostics are copied out through the `Errors` parameter.

## Dependencies

The header includes clang-tidy core and diagnostic headers, AST matchers, Clang frontend/tooling/refactoring headers, LLVM path support, and standard map/memory headers. It depends heavily on Clang tooling's in-memory execution path.

## Integration Points

Many clang-tidy unit tests use this header as their execution layer. It standardizes default language flags, Objective-C flags based on extension, include path setup, diagnostic collection, and fix-it application across utility and module tests.

## Risks

Harness defaults influence many tests: C++ files use `-std=c++20`, delayed template parsing is disabled, and all checks are enabled. Replacement conflict handling is intentionally minimal and returns an empty string after printing errors. Tests that depend on check constructor access to context rely on checks being created inside `CreateASTConsumer`.

## Test and Build Signals

This header is not a standalone test, but compilation and successful execution of dependent clang-tidy tests signal that the harness remains compatible with `ClangTidyCheck`, `ToolInvocation`, diagnostics, and replacement APIs.
