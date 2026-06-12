# Research: sources/llvm-project/flang/unittests/Common/FortranFeaturesTest.cpp

## Purpose
This GoogleTest file validates Flang's language-feature option naming and user-facing hint text. It concentrates on the mapping from `LanguageFeature` enum names to lowercase hyphenated command-line spelling and on the diagnostic hint emitted by language-feature controls.

## Important APIs/Data Structures
- `Fortran::common::LanguageFeature` supplies the feature enum values.
- `EnumToString(LanguageFeature::...)` provides canonical enum spellings.
- `Fortran::common::details::CamelCaseToLowerCaseHyphenated()` is the private conversion routine under test.
- `LanguageFeatureControl` and related support in `flang/Support/Fortran-features.h` drive feature enablement and hints.
- GoogleTest `TEST`, `EXPECT_EQ`, and related assertions capture expected spellings.

## Control Flow
The first test enumerates many `LanguageFeature` values and checks their expected flag spelling one by one. The later hint-language test configures feature control state, asks for the diagnostic hint associated with a language feature, and verifies that the suggested spelling matches the flag format used by Flang diagnostics.

## Dependencies
The file depends only on `gtest/gtest.h` and `flang/Support/Fortran-features.h`. It reaches into `Fortran::common::details`, so it is intentionally coupled to a helper that is not a public compiler-driver API.

## Integration Points
These checks protect the spelling contract shared by parser diagnostics, feature controls, and command-line options such as `-pedantic`, `-std`, and feature-specific flags. Any new `LanguageFeature` should be considered here if its enum name has unusual acronym or capitalization behavior.

## Risks
The test is broad but literal: a spelling policy change requires many expected strings to be updated. Because it calls a detail function, refactoring the helper can break the unit test even if public behavior remains compatible.

## Test/Build Signals
This source is part of the Flang common unit-test area and is built as a GoogleTest. Passing it signals that feature names and hint language remain stable for diagnostics and option documentation.
