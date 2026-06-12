# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/CheckUtils.h

## Purpose
Provides a small inline helper for emitting configuration diagnostics for deprecated clang-tidy check aliases.

## Important APIs/Data Structures
Exports `diagDeprecatedCheckAlias(ClangTidyCheck &Check, const ClangTidyContext &Context, StringRef DeprecatedName, StringRef CanonicalName)`.

## Control Flow
The helper returns unless the deprecated alias is enabled and the canonical check is not enabled. In the remaining case it emits a `configurationDiag` telling the user to use the canonical check name.

## Dependencies
Includes `../ClangTidyCheck.h` for `ClangTidyCheck`, `ClangTidyContext`, and diagnostic APIs.

## Integration Points
Included directly by alias checks or module code that needs to warn about deprecated check names without duplicating the diagnostic logic.

## Risks
Because it is inline, message wording changes affect every caller at compile time. It relies on `Context.isCheckEnabled` semantics matching alias/canonical check registration.

## Test/Build Signals
Compilation validates the inline helper. Tests should come from check alias configuration tests that enable only the deprecated alias versus both alias and canonical names.
