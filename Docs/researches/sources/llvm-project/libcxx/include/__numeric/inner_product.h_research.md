# Research: sources/llvm-project/libcxx/include/__numeric/inner_product.h

## Purpose
Implements `std::inner_product`, combining two input ranges into a single accumulated result.

## Important APIs/data structures
The header defines the default overload using `+` and `*`, and a custom overload accepting accumulation and transform binary operations.

## Control flow
The algorithm advances both input iterators together until the first range ends. Each iteration combines the two current elements and folds the result into `init`, moving `init` in C++20 and later.

## Dependencies
It depends on configuration macros and `std::move`.

## Integration points
Included by `<numeric>` for dot-product-like operations and custom pairwise folds.

## Risks
The second range must contain at least as many elements as the first. Evaluation is left-to-right and not parallel. Move-aware accumulation can affect custom accumulator types.

## Test/build signals
Tests should cover empty ranges, custom operations, different iterator types for the two ranges, move-sensitive accumulators, constexpr C++20 use, and output value type conversions.
