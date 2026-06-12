# Research: sources/gcc/libstdc++-v3/include/bits/formatfwd.h

## Purpose
This header is the forward-declaration and concept-definition layer for libstdc++ formatting support. It establishes the public formatting class templates plus internal concepts and enums needed by `<format>` and range-formatting code without pulling in the full implementation.

## Important APIs/Data Structures
- Public forward declarations:
  - `basic_format_context`
  - `basic_format_parse_context`
  - `formatter`
- Internal formatting concepts and helpers in `std::__format`:
  - `__char`
  - `_Align`
  - `_Spec`
  - `__formatter_str`, `__formatter_int`, `__formatter_ptr`
  - `__parsable_with`
  - `__formattable_with`
  - `_Iter_for` / `_Iter_for_t`
  - `__formattable_impl`
  - `__has_debug_format`
- Range-formatting surface when `__glibcxx_format_ranges` is enabled:
  - `concept formattable`
  - `range_formatter`
  - `range_format`
  - `format_kind`
  - helper concepts `__const_formattable_range` and `__simply_formattable_range`
- Print optimization hook:
  - `enable_nonlocking_formatter_optimization`

## Control Flow
1. The file is only active if `bits/version.h` has already enabled `__glibcxx_format`.
2. It forward declares the main formatting types so later headers can refer to them cheaply.
3. Internal concepts check whether a formatter type is semiregular and whether `parse` and `format` have the expected signatures for a given context.
4. `formattable` is then defined in terms of those internal concept checks.
5. For ranges, the header classifies supported range formatting shapes and provides the intentionally non-instantiable primary `format_kind` variable template that users or the library can specialize.

## Dependencies
- Includes `<concepts>` and `<type_traits>`.
- Includes `bits/ranges_base.h` when range-formatting support is enabled.
- Relies on feature macros such as `__glibcxx_format`, `__glibcxx_format_ranges`, `_GLIBCXX_USE_WCHAR_T`, and `__glibcxx_print`.

## Integration Points
- Serves as the front door for the rest of libstdc++’s `<format>` implementation.
- `formatter` specializations, format contexts, and range formatters all depend on the declarations and concepts defined here.
- The `format_kind` and `formattable` interfaces are extension/customization points for user-defined types and ranges.
- The print-optimization variable template connects this file to newer nonlocking print facilities.

## Risks
- This header is mostly declarative, but mistakes in concepts such as `__parsable_with` or `__formattable_with` would ripple into formatter participation and diagnostics across the entire formatting subsystem.
- The `format_kind` primary template intentionally hard-errors via `static_assert(false)` if instantiated; callers must only touch it through valid specializations.
- Feature gating and dependency order matter: the comment explicitly requires `bits/version.h` to have been included first.

## Test/Build Signals
- Compile-time concept tests are the primary signal, especially for formatter participation, parse/format signature checking, and range formatter enablement.
- `<format>` and `<print>` conformance tests that instantiate formatters, custom formatters, and range-formatting paths will exercise the declarations and concepts defined here.
