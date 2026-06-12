# Research: sources/llvm-project/libcxx/include/__format/format_to_n_result.h

## Purpose
This header defines the result object returned by `std::format_to_n`. It pairs the final output iterator with the total formatted size.

## Important APIs/Data Structures
- `format_to_n_result<OutIt>` has public members `out` and `size`.
- `size` uses `iter_difference_t<OutIt>`.
- Class template argument deduction is enabled with `_LIBCPP_CTAD_SUPPORTED_FOR_TYPE`.

## Control Flow
There is no runtime logic in this header. `format_functions.h` fills the object after formatting through a truncating/counting buffer.

## Dependencies
The file depends on libc++ config and iterator incrementable traits. It is active for C++20 and later.

## Integration Points
`format_functions.h` returns this type from both non-locale and locale `format_to_n` overloads. The buffer layer computes the stored iterator and size.

## Risks
The member names and aggregate-like layout are standard-facing. Changing `size`'s type or CTAD behavior would break API compatibility. Tests should verify the result size means the total output size, not just the number of characters written.

## Test/Build Signals
Tests should cover CTAD, member accessibility, output iterator type preservation, truncation where `n` is smaller than output, zero-length output allowance, and wide-character overload integration.
