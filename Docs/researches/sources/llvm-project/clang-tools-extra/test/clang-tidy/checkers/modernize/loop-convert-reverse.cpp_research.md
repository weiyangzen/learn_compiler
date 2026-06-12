# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-reverse.cpp

## Purpose
This test verifies reverse-loop conversion in `modernize-loop-convert`, including C++20 `std::ranges::views::reverse` support and custom reverse-range helper configuration.

## Important APIs/Data Structures
- Multiple RUN lines test C++20 ranges, custom `llvm::reverse`, custom header spelling, disabled reverse conversion, and invalid option combinations.
- `ADL::Reversable<T>` models a container with reverse iterators and ADL-visible begin/end helpers.
- Check suffixes include `RANGES`, `CUSTOM`, `CUSTOM-NO-SYS`, `CUSTOM-SYS`, and `CUSTOM-NO-HEADER`.

## Control Flow
The file sets include-fix expectations first, then defines a reversible container and tests reverse iteration over const and non-const containers. Configuration determines whether the fix wraps the range in `std::ranges::views::reverse`, `llvm::reverse`, or produces no conversion.

## Dependencies
C++20 runs depend on `<ranges>` insertion. Custom runs depend on configured helper name and optional `llvm/ADT/STLExtras.h` header spelling. Some RUN lines use `count 0` to assert no diagnostics when reverse conversion is unavailable or disabled.

## Integration Points
This integrates loop-convert with reverse iterator recognition, language-standard gating, check options, include insertion, ADL, and const/mutable range-variable analysis.

## Risks
Incorrect reverse conversion can invert semantics or require unavailable library support. Header insertion and option validation are also risky, especially when only a header is provided without a helper function.

## Test/Build Signals
Passing requires the C++20 and custom-helper `%check_clang_tidy` runs to match fixes, the C++17/disabled runs to emit zero diagnostics, and the invalid-option run to produce the expected configuration warning.
