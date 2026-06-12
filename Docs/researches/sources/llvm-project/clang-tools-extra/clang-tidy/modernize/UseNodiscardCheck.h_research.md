# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseNodiscardCheck.h

## Purpose
Declares the nodiscard modernization check.

## Important APIs/Data Structures
Stores `NoDiscardMacro` from `ReplacementString`. Overrides language support dynamically rather than with a simple inline standard check.

## Control Flow
The class registers matchers, handles diagnostics/fixes, stores options, and decides language support based on the configured replacement spelling.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-nodiscard`. Header examples show insertion before return types.

## Risks
The stored replacement string can be an attribute, compiler attribute, or macro; implementation must validate macro availability before fixing.

## Test/Build Signals
Build validates dynamic language support override. Tests should cover default and custom `ReplacementString`.
