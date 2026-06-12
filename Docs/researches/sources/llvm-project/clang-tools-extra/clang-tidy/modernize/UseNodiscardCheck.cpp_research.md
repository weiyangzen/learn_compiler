# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNodiscardCheck.cpp

## Purpose
Implements `modernize-use-nodiscard`, suggesting `[[nodiscard]]` or a configured replacement for suitable const member functions.

## Important APIs/Data Structures
Uses `CXXMethodDecl` matchers for const methods, return types, overload operators, conversion operators, mutable fields, parameter packs, template-dependent types, and `WarnUnusedResult` attributes.

## Control Flow
The matcher selects non-void const inline/definition-style methods that are not already nodiscard-like, not operators/conversions/variadic/noreturn/template-dependent, not on classes with mutable fields, and without output-like pointer/non-const-reference/function parameters. `check` skips invalid/macro locations, diagnoses at the return location, verifies a configured macro exists unless using an attribute spelling, and inserts the replacement string.

## Dependencies
Depends on AST declarations/types and AST matchers.

## Integration Points
Registered as `modernize-use-nodiscard`. Option `ReplacementString` defaults to `[[nodiscard]]`. Language support is C++17 for the standard attribute, or any C++ mode when a macro/attribute spelling is configured.

## Risks
The heuristic can still flag const methods whose return value is intentionally optional because of side effects. Custom macro replacements are diagnostic-only when the macro is not defined.

## Test/Build Signals
Tests should include pure query methods, void returns, pointer/reference parameters, mutable classes, operators/conversions, template returns, existing nodiscard/warn-unused attributes, macro replacement strings, and language gating.
