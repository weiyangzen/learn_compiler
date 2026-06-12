# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/ExplicitConstructorCheck.h

## Purpose
Declares the clang-tidy check that requires single-argument constructors and conversion operators to be explicit where appropriate.

## Important APIs/Data Structures
`ExplicitConstructorCheck` derives from `ClangTidyCheck`, has an inline constructor, supports C++ only, and overrides `registerMatchers` and `check`.

## Control Flow
The class contract is stateless. Matcher registration selects constructors/conversion operators and `check` emits diagnostics and fix-its.

## Dependencies
Includes the clang-tidy base class; implementation provides AST matcher and lexer dependencies.

## Integration Points
Registered by the misc module under `misc-explicit-constructor`. It participates in standard clang-tidy diagnostic and fix-it flows.

## Risks
No options or state are declared here, so behavior changes must be made in matcher/check logic.

## Test/Build Signals
Build validates that AST matcher override declarations are available. Tests should run in C++ mode and verify no diagnostics in non-C++ modes.
