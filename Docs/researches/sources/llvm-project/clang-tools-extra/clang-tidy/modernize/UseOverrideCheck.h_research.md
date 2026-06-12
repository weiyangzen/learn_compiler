# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseOverrideCheck.h

## Purpose
Declares the override modernization check.

## Important APIs/Data Structures
Stores five options: `IgnoreDestructors`, `IgnoreTemplateInstantiations`, `AllowOverrideAndFinal`, `OverrideSpelling`, and `FinalSpelling`.

## Control Flow
The class is active in C++11 and later, registers matchers, checks methods, and stores all option values.

## Dependencies
Includes `../ClangTidyCheck.h`.

## Integration Points
Registered as `modernize-use-override`. The header describes the C++11 `override` preference and `virtual` removal.

## Risks
Custom spellings make fix-it generation dependent on macro definitions, which the implementation must validate.

## Test/Build Signals
Build validates option-backed declarations and callback signatures. Tests should verify all stored options.
