# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtset/format.functions.tests.h

## Purpose
Provides the large shared test matrix for formatting set-like ranges with `range_format::set`. It is included by set format-function drivers so the same behavioral cases run through multiple public formatting APIs.

## Important APIs and Data Structures
Defines templated helpers such as `test_char_default`, `test_char_string`, `test_char_escaped_string`, `test_char_to_wchar`, `test_bool`, `test_bool_multiset`, `test_int`, `test_floating_point`, `test_pointer`, `test_string`, `test_status`, `test_pair_tuple`, `test_tuple_int`, `test_tuple_int_int_int`, and `test_adaptor`. It also defines an `adaptor` range with `std::format_kind<adaptor> == std::range_format::set`.

## Control Flow
The `format_tests` driver calls each typed helper with a supplied `check` callback and `check_exception` callback. Each helper builds representative `std::set`, `std::multiset`, or unordered-set inputs, checks default and typed format specs, and delegates output or exception validation to the including driver.

## Dependencies
Includes standard `<format>` support plus set containers, tuple/pair or helper headers as needed. The shared tests depend on libc++ test helpers such as `format.functions.common.h`, `make_string.h`, `platform_support.h`, `test_macros.h`, `assert_macros.h`, `concat_macros.h`, and `test_format_context.h` in the listed drivers.

## Integration Points
These files validate libc++'s C++23 `range-default-formatter<range_format::set, R, charT>` path and the public `std::formatter` specialization selected for set-like ranges. They connect the parser, underlying element formatter propagation, locale-sensitive formatting hooks, and both `char` and `wchar_t` format contexts.

## Risks
Set formatting is sensitive to ordering, bracket/separator defaults, propagation of parsed element specs, and exact `format_error::what()` text in libc++ tests. Regressions can also hide behind `std::format` compile-time checking, so `vformat` coverage remains important for invalid runtime format strings.

## Test and Build Signals
The tests are unsupported before C++23 and carry `GCC-ALWAYS_INLINE-FIXME`; format-function drivers also XFAIL when floating-point `to_chars` or LLVM libc temporary-file support is unavailable. Passing signals include runtime assertions, exception validation, and wide-character runs when enabled.
