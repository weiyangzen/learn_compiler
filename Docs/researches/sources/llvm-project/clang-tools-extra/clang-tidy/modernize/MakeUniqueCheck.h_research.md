# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeUniqueCheck.h

## Purpose
Declares the `modernize-make-unique` check.

## Important APIs/data structures
`MakeUniqueCheck` derives from `MakeSmartPtrCheck`, overrides `getSmartPointerTypeMatcher` and `isLanguageVersionSupported`, and stores `RequireCPlusPlus14`.

## Control flow
Construction determines whether the default standard `std::make_unique` is being used. The base class runs the transformation; this subclass enforces language availability and unique-pointer type matching.

## Dependencies
Depends on `MakeSmartPtrCheck.h`.

## Integration points
Inherits base smart-pointer options. Custom make-function configuration alters language gating.

## Risks
The default language gate must reflect standard library availability. Incorrect gating could suggest unavailable APIs in C++11.

## Test/build signals
Tests should validate default C++14 requirement and C++11 custom-function behavior.
