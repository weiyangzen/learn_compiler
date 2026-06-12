# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/RenamerClangTidyCheck.h

## Purpose
`RenamerClangTidyCheck.h` declares an abstract base class for clang-tidy checks that enforce naming rules on declarations and macros.

## Important APIs/data structures
- `RenamerClangTidyCheck` finalizes matcher registration, checking, preprocessor callbacks, and end-of-TU emission for derived checks.
- `ShouldFixStatus` describes whether a failure can be automatically fixed or should be suppressed.
- `FailureInfo` stores the kind string and proposed replacement.
- `NamingCheckFailure` stores failure info, fix status, and raw usage locations.
- `NamingCheckId` keys failures by source location and original name.
- Protected virtual hooks let derived checks define declaration failures, macro failures, and diagnostic text.

## Control flow
Derived classes provide policy hooks and optionally call `storeOptions()` when overriding it. The base class performs all AST and macro collection, then asks the hooks only when it finds candidate identifiers.

## Dependencies
The header depends on `ClangTidyCheck`, `MacroInfo`, LLVM dense maps/sets, function wrappers, and standard optional/string utilities.

## Integration points
Naming checks in clang-tidy can inherit from this class to avoid duplicating traversal and multi-location fix-it logic.

## Risks
Derived classes should not add their own matcher traversal because the base class owns it. Fix-up strings must be valid identifiers and must not conflict with keywords or active macros if automatic fixes are expected.

## Test/build signals
Compilation validates derived-check contracts. Tests for derived checks should confirm that base aggregation emits one diagnostic with all expected fix-its.
