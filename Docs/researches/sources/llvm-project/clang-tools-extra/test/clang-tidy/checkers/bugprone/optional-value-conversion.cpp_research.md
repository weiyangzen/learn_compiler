# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/optional-value-conversion.cpp

## Purpose
This is the main C++17 regression test for `bugprone-optional-value-conversion`. It checks warnings and fix-its when code dereferences an optional only to pass or assign it back to the same optional type.

## Important APIs and Data Structures
Important data structures are minimal `std::optional`, `boost::optional`, `absl::optional`, and configurable `CustomOptional`. Important APIs include `operator*`, `value`, `get`, `value_or`, `std::move`, by-value, by-reference, and rvalue-reference receiver functions.

## Control Flow
The `incorrect` section exercises direct values, pointers to optionals, explicit `operator*`, `value()`, moved values, nested optionals, and Boost/Abseil optionals. A second RUN line configures custom optional type and value methods. The `correct` section proves different optional element types, `value_or`, unevaluated `decltype`, and non-matching conversions do not warn.

## Dependencies
It depends on check options `OptionalTypes` and `ValueMethods`, C++17 mode, and `--fix-notes` for replacement verification.

## Integration Points
It integrates matching, diagnostics, notes/fixes, third-party optional names, and user-configurable type/method recognition.

## Risks
Risks include unsafe fix-its around `std::move`, double dereference expressions, nested optionals, and configurable method regexes.

## Test/Build Signals
Signals are default and `CUSTOM` check suffixes, warnings on only the redundant dereferences, and fixes replacing dereferenced values with the original optional expression.
