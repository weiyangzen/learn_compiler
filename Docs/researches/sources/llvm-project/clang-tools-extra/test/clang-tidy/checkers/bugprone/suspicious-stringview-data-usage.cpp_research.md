# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-stringview-data-usage.cpp

## Purpose
This fixture tests `bugprone-suspicious-stringview-data-usage`, which warns when `std::string_view::data()` is passed to callees that may expect a null-terminated string without receiving size information.

## Important APIs/Data Structures
It includes `<string>` and defines helper structs `View`, `Pair`, and `ViewWithSize`. It declares overloads of `something` and `something_str` to represent unsafe and safe call signatures.

## Control Flow
`invalid` passes `sv.data()` through direct arguments, member paths, and multi-argument contexts that lack matching size information. `valid` covers calls with explicit size, conversion to `std::string`, safe object packaging, and other accepted patterns.

## Dependencies
The RUN line uses `%check_clang_tidy -std=c++17-or-later` with default checker options.

## Integration Points
It validates recognition of string-view data calls, association with corresponding `size()` arguments, overload handling, member access paths, and callee argument analysis.

## Risks
The checker can false-positive when a callee is known to accept non-null-terminated ranges through other contracts. It can false-negative if size propagation is indirect or wrapped.

## Test/Build Signals
Passing means warnings are emitted only when `data()` escapes without size context and safe size-bearing calls remain accepted.
