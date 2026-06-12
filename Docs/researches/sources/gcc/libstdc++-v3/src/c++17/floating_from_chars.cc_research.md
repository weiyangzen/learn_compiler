# Research: sources/gcc/libstdc++-v3/src/c++17/floating_from_chars.cc

## Purpose
Implements libstdc++'s floating-point overloads of `std::from_chars`. The file selects between a fast decimal parser (`fast_float`), a locale-forced `strtod` fallback path, custom hexadecimal parsing, and ABI-specific overloads for `long double`, `_Float128`, `__ieee128`, and 16-bit floating formats.

## Important APIs/Data Structures
- Feature-selection macros:
  - `USE_STRTOD_FOR_FROM_CHARS`
  - `USE_STRTOF128_FOR_FROM_CHARS`
  - `USE_LIB_FAST_FLOAT`
- `buffer_resource`: small custom `pmr::memory_resource` used by the `strtod` path to minimize allocation.
- `pattern(...)`, `find_end_of_float(...)`, and `from_chars_impl(...)`: helpers that normalize and validate strings before passing them to C library conversion functions.
- `auto_locale` and `auto_ferounding`: RAII guards that force `"C"` locale parsing and restore floating-point rounding mode to `FE_TONEAREST` when needed.
- Fast-float integration types:
  - `fast_float::floating_type_float16_t`
  - `fast_float::floating_type_bfloat16_t`
  - many `binary_format<>`, `to_float`, and `to_extended` specializations for 16-bit formats
- Exported entry points:
  - `std::from_chars` overloads for `float`, `double`, `long double`, and sometimes `_Float128` / `__ieee128`
  - internal cold entry points `__from_chars_float16_t` and `__from_chars_bfloat16_t`
  - ABI aliases for long-double compatibility symbol variants

## Control Flow
- Compile-time configuration decides the primary implementation strategy:
  - Decimal `float`/`double` parsing uses `fast_float` when IEEE prerequisites are met.
  - Locale-safe `strtod`/`strtof`/`strtold` parsing is enabled when `uselocale` support is available.
  - Hexadecimal parsing uses a separate internal path because `fast_float` only covers decimal formats.
- The `strtod` path:
  - validates requested `chars_format`,
  - materializes a null-terminated pattern string in a small buffer,
  - temporarily switches to the `"C"` locale,
  - forces round-to-nearest where possible,
  - calls the correct C conversion routine,
  - translates `ERANGE` into `std::errc::result_out_of_range` with special handling for denormals.
- The fast path:
  - includes the vendored `fast_float` header,
  - extends it with 16-bit format traits and conversion helpers,
  - calls `fast_float::from_chars` or `from_chars_16` for decimal parsing,
  - falls back to a dedicated hex parser when `chars_format::hex` is requested.
- The bottom-level exported overloads dispatch by type and configuration, including compatibility aliases for alternate long-double ABIs.

## Dependencies
- Standard headers: `<charconv>`, `<bit>`, `<limits>`, `<string>`, `<memory_resource>`, `<cfenv>`, `<cfloat>`, `<cmath>`, `<cstdlib>`, `<cstring>`, `<locale.h>`.
- Optional platform header: `<xlocale.h>` when available.
- Third-party dependency: `fast_float/fast_float.h`.
- C library conversion routines: `strtof`, `strtod`, `strtold`, and optionally `__strtof128` / `__strtoieee128`.
- ABI and platform macros heavily influence behavior, especially long-double compatibility flags.

## Integration Points
- This file supplies the out-of-line implementation for floating `std::from_chars` declared in `<charconv>`.
- It bridges standard-library API expectations with both a vendored high-performance parser and libc conversion routines.
- The 16-bit float entry points are internal library hooks that adapt parsing results into the storage representation expected by other libstdc++ components.
- Build integration is explicit in `src/c++17/Makefile.am`, including special recompilation with `-mabi=ibmlongdouble` for alternate long-double compatibility.

## Risks
- The file deliberately mixes several parsing engines, so semantic parity across decimal, hexadecimal, fast, and fallback paths is a major maintenance risk.
- The `strtod` fallback can allocate via locale creation or buffer growth, which the file notes is non-conforming for `from_chars` and can surface `errc::not_enough_memory`.
- ABI-specific overload and alias logic for `long double` / 128-bit types is fragile and architecture-dependent.
- Correct handling of subnormals, overflow/underflow, NaN payload syntax, rounding mode restoration, and locale isolation are all easy regression areas.

## Test/Build Signals
- Build behavior depends on platform feature detection: IEEE format macros, `uselocale`, long-double ABI settings, and optional `_Float128` / `__ieee128` support.
- Decimal and hexadecimal floating `from_chars` tests are the direct validation surface.
- Edge-case tests are especially important: NaN/infinity parsing, fixed vs scientific format enforcement, range errors, subnormal results, 16-bit float conversions, and alternate long-double ABI symbol availability.
