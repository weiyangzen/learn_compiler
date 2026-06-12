# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/qualified-auto.cpp

## Purpose
Main suite for `readability-qualified-auto`, requiring explicit `auto *`, `auto &`, or const-qualified forms when `auto` deduces pointer or reference-like types.

## Important APIs/Data Structures
Defines typedefs, using aliases, functions returning pointers/values, vector loops, templates, function pointer typedefs, custom `std::array` and iterator-like types, and configured `AllowedTypes` plus `IgnoreAliasing`.

## Control Flow
Positive examples expect warnings and fix-its for ambiguous `auto`. Negative examples cover allowed type regexes, aliases, macros, non-pointer values, and contexts where qualification would be wrong.

## Dependencies
Depends on clang type deduction, canonical type inspection, range-for parsing, template instantiation, and clang-tidy option matching.

## Integration Points
This is the central regression file for the check's type-analysis and source-rewrite behavior, with companion files for C++20 and option variants.

## Risks
The highest risk is confusing the pointer's constness with the pointee's constness or bypassing user-configured allowed types. Alias handling can also produce noisy or unsafe diagnostics.

## Test/Build Signals
Passing requires both default and `ALIAS` check suffixes to agree with the expected diagnostics/fixes across 456 lines of fixtures.
