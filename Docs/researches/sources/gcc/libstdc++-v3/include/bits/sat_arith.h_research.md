# Research: sources/gcc/libstdc++-v3/include/bits/sat_arith.h

## Purpose
This header implements the C++26 saturation arithmetic primitives for integers. Instead of allowing overflow or truncation to wrap, these functions clamp results to the destination type’s minimum or maximum representable value.

## Important APIs and Data Structures
- `std::saturating_add`
- `std::saturating_sub`
- `std::saturating_mul`
- `std::saturating_div`
- `std::saturating_cast`
- All functions are constrained to signed or unsigned integer types using `__is_signed_or_unsigned_integer`.
- Numeric limits are sourced from `__gnu_cxx::__int_traits`.

## Control Flow
- `saturating_add`, `saturating_sub`, and `saturating_mul` first attempt the native operation with `__builtin_*_overflow`; on success they return the computed value, and on overflow they clamp according to signedness and sign.
- `saturating_div` asserts the divisor is nonzero and special-cases signed minimum divided by `-1`, which would overflow in two’s-complement arithmetic.
- `saturating_cast` compares source and destination signedness and bit widths at compile time, then clamps only when the input lies outside the target type’s representable range.

## Dependencies
- Includes `bits/version.h`, `<concepts>`, and `ext/numeric_traits.h`.
- Feature-gated by `__glibcxx_saturation_arithmetic`.
- Uses standard type traits such as `is_signed_v`, `is_unsigned_v`, and `make_unsigned_t`.

## Integration Points
- This is an internal header for the public numeric facility advertised as `@headername{numeric}`.
- The implementation is self-contained and does not depend on larger subsystems, making it a reusable building block for numeric code once the feature is enabled.

## Risks
- `saturating_div` uses `__glibcxx_assert(__y != 0)`, so divide-by-zero protection is a debug assertion rather than a standard exception path.
- The logic assumes compiler support for built-in overflow intrinsics; portability inside libstdc++ is tied to supported compiler targets.
- Signed/unsigned cross-casts in `saturating_cast` are subtle and rely on the exact `__int_traits` width metadata being correct.

## Test and Build Signals
- Entire file is gated behind the C++26 feature macro `__glibcxx_saturation_arithmetic`.
- The code is constexpr-friendly and mostly branchy but small, making it ideal for both compile-time and runtime tests.
- Edge-value tests should focus on min/max boundaries, mixed signedness casts, and the `INT_MIN / -1` case.
