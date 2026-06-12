# Research: sources/llvm-project/libcxx/include/__numeric/inclusive_scan.h

## Purpose
Implements sequential C++17 `std::inclusive_scan` overloads.

## Important APIs/data structures
The file defines overloads with explicit initial value and binary operation, with binary operation only, and with default `std::plus<>`.

## Control flow
The explicit-init overload loops over the input, updates the running value with the current element, and writes it. The no-init overload initializes from the first input element, writes it, and delegates the remainder to the explicit-init overload.

## Dependencies
It depends on `std::plus<>`, iterator traits, and move support.

## Integration points
Included by `<numeric>` for standard prefix-sum style operations. PSTL provides execution-policy overloads elsewhere.

## Risks
The no-init overload requires a readable first element for non-empty ranges and uses value_type as the accumulator. Operation order is sequential and visible.

## Test/build signals
Tests should cover empty ranges, one-element ranges, custom operations, explicit initial values, output iterator categories, constexpr C++20 evaluation, and C++17 feature gating.
