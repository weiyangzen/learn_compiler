# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/QualifiedAutoCheck.h

## Purpose
Declares the `QualifiedAutoCheck` clang-tidy check for making pointer and reference qualifications explicit in `auto` declarations.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, supports C++11 and later through `isLanguageVersionSupported`, and overrides `storeOptions`, `registerMatchers`, and `check`. Private configuration fields are `AddConstToQualified`, `AllowedTypes`, and `IgnoreAliasing`.

## Control Flow
The framework constructs the check with options, then the implementation registers matchers and emits fix-its for bound declarations. The header establishes that no preprocessor callbacks are involved.

## Dependencies
Includes `../ClangTidyCheck.h`; matcher and option types are referenced through clang-tidy interfaces.

## Integration Points
Used by `ReadabilityTidyModule.cpp` under `readability-qualified-auto`. Its option fields must match the names stored in the `.cpp`.

## Risks
Because this check rewrites type spelling, range calculation and option persistence are critical. Changes to member names or constructor initialization must stay synchronized with the implementation.

## Test/Build Signals
Compilation validates the class signature. Tests should confirm C++11 gating, option defaults, and that no matches occur in unsupported language modes.
