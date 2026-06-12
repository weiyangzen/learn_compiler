# Research: sources/gcc/libstdc++-v3/include/ext/numeric_traits.h

## Purpose
This header provides lightweight compile-time numeric traits for built-in integer and floating types, intended as a smaller alternative to `<limits>` for common constants used throughout libstdc++.

## Important APIs/Data Structures
- `__is_integer_nonstrict<_Tp>`: like `is_integral`, but also intended to handle non-standard built-in integer types such as `__int20`.
- `__numeric_traits_integer<_Value>`: exposes `__is_signed`, `__digits`, `__min`, and `__max`.
- `__numeric_traits_floating<_Value>`: exposes `__max_digits10`, `__is_signed`, `__digits10`, and `__max_exponent10`.
- `__numeric_traits<_Value>`: top-level trait aliasing integer or floating specializations.
- `__int_traits<_Tp>`: C++11 convenience alias for integer traits.

## Control Flow
- Integer traits compute signedness and digit counts at compile time from type width and arithmetic properties.
- Macro specializations patch `__is_integer_nonstrict` for compiler-provided `__intN` types whose value width differs from object representation width.
- Floating traits use compiler predefined constants such as `__FLT_DIG__`, `__DBL_MANT_DIG__`, and `__LDBL_MAX_10_EXP__`.
- Additional specializations exist for alternate 128-bit long-double compatibility modes (`__ibm128` and `__ieee128`) when the platform defines them.

## Dependencies
- `<bits/cpp_type_traits.h>` and `<ext/type_traits.h>`.
- Compiler predefined numeric macros for floating-point characteristics.

## Integration Points
- Used by GNU extension allocators such as `_ExtPtr_allocator` to compute `max_size` cheaply.
- Serves as a small internal numeric-properties source where including `<limits>` would be heavier or unavailable as constexpr in older language modes.

## Risks
- This is intentionally narrower than `std::numeric_limits`; callers must not assume full numeric-limits semantics.
- Support for non-standard integer and 128-bit floating types is macro- and target-dependent.
- The compile-time arithmetic for integer min/max is subtle and depends on two's-complement-style assumptions embedded in the formulas.

## Test/Build Signals
- Coverage should include standard integer types, standard floating types, and any target-specific `__intN` or alternate-128 types enabled by the toolchain.
- A good signal is whether `max_size()` computations in dependent allocators remain constexpr and correct across language modes.
