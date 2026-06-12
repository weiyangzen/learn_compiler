# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IdentifierNamingCheck.h

## Purpose
Declares `IdentifierNamingCheck`, the clang-tidy renamer-based check for enforcing configured identifier naming conventions.

## Important APIs/Data Structures
The header defines `CaseType`, `HungarianPrefixType`, `HungarianNotationOption`, `NamingStyle`, `HungarianNotation`, and `FileStyle`. It exposes classification, style matching, fixup, failure-info, and per-file style lookup methods. It specializes `OptionEnumMapping` for `CaseType`.

## Control Flow
The check derives from `RenamerClangTidyCheck`, so the base class drives declaration and macro discovery while this class supplies failure information and diagnostic text. File styles are loaded from options, cached by path, and used to classify each named declaration.

## Dependencies
Depends on `RenamerClangTidyCheck`, LLVM string maps and regex, clang declaration types, and clang-tidy option mapping.

## Integration Points
The class is the contract between the readability naming implementation and the generic renamer framework. The many public helpers are used internally by the `.cpp` implementation to support testing and style composition.

## Risks
The option surface is broad, so changing enum values, style-kind ordering, or option naming can break existing `.clang-tidy` configs. Cached mutable state means behavior depends on correct per-file lookup and lifetime.

## Test/Build Signals
Build validates inheritance from `RenamerClangTidyCheck` and enum option mapping. Tests should verify option parsing, style lookup, diagnostic formatting, and fix-up output across declaration categories.
