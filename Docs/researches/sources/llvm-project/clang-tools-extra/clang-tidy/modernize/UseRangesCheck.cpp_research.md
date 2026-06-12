# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/UseRangesCheck.cpp

## Purpose
Implements the modernize-specific configuration for `modernize-use-ranges`, replacing iterator-pair standard algorithm calls with `std::ranges` calls.

## Important APIs/Data Structures
Defines algorithm name arrays for single-range, two-range, and pivot-range signatures. Provides `StdReplacer`, `StdAlgorithmReplacer`, and `StdNumericReplacer` subclasses of `utils::UseRangesCheck::Replacer`.

## Control Flow
`getReplacerMap` builds a map from `::std::<algorithm>` names to replacers that return `std::ranges::<name>` and required headers. It registers `<algorithm>` algorithms for C++20 and `std::iota` with `<numeric>` only in C++23. The check also provides free begin/end pairs and reverse begin/end descriptors, optionally choosing reverse pipe behavior from `UseReversePipe`.

## Dependencies
Depends on `../utils/UseRangesCheck.h`, LLVM containers/ref-counting utilities, and standard initializer/list support.

## Integration Points
Registered as `modernize-use-ranges`. It inherits the generic ranges transformation engine from `utils::UseRangesCheck` and supplies standard-library-specific replacers. Option `UseReversePipe` augments base options.

## Risks
Algorithm signature tables must match real ranges overloads. `std::iota` availability is C++23-specific. Reverse iterator conversion depends on `std::views::reverse` and `<ranges>`.

## Test/Build Signals
Tests should cover representative single/two/pivot algorithms, header insertion, `std::iota` C++23 gating, free `begin`/`end`, reverse begin/end, and `UseReversePipe`.
