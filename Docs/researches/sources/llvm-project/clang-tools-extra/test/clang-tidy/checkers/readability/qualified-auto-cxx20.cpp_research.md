# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/qualified-auto-cxx20.cpp

## Purpose
C++20-specific coverage for `readability-qualified-auto`, including modern range or iterator contexts that use deduced pointer-like types.

## Important APIs/Data Structures
Includes `<vector>` and uses functions `foo` and `bar` with `auto` declarations. The key API is type deduction for pointers/iterators under C++20.

## Control Flow
The file declares unqualified `auto` variables where the deduced type is pointer-like and expects the check to suggest `auto *`, `const auto *`, or related qualified forms.

## Dependencies
Requires C++20 mode and standard vector declarations.

## Integration Points
Extends qualified-auto coverage to C++20 parsing and library idioms, complementing the larger standard-neutral file.

## Risks
C++20 language changes and range-style constructs can affect type deduction and source ranges. Bad fixes can introduce invalid pointer qualifiers.

## Test/Build Signals
Passing requires the `%check_clang_tidy -- -- -std=c++20` run to match the expected qualified-auto diagnostics and fixes.
