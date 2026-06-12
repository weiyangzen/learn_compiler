# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_tests.h

## Purpose
This header is the shared conformance matrix for libc++ tests of top-level `<format>` functions. It does not choose a concrete API itself; instead, it accepts generic `check` and `check_exception` callables so many drivers can reuse the same expected outputs against `format`, locale `format`, `format_to`, `format_to_n`, and dynamic-format variants.

## Important APIs and data structures
The main dispatcher is `format_tests<CharT, execution_modus modus>(check, check_exception)`. `execution_modus::partial` runs core coverage; `execution_modus::full` adds exhaustive type-specific and buffer-boundary tests. Key helpers include `invalid_types`, `format_test_buffer_copy`, `format_test_buffer_full`, `format_test_string`, `format_test_string_unicode`, `format_test_bool`, integer and char formatter helpers, many floating-point helpers by presentation type, pointer tests, custom `status` handle tests from `format.functions.common.h`, and `format_test_buffer_optimizations`. `format_tests_char_to_wchar_t` covers formatting narrow `char` values into wide output.

## Control flow
Drivers call `format_tests` with a concrete checker. The dispatcher first tests brace escaping, argument IDs, and many-argument storage. It conditionally runs buffer copy/fill stress cases in full mode, then walks invalid format strings, char/string/bool/integer/floating-point/pointer/custom-handle formatting, and finally libc++ internal output-buffer optimization cases. Subhelpers layer valid output checks and exception checks for invalid specifier options, dynamic width/precision errors, range errors, and invalid presentation types.

## Dependencies
The header includes `<format>`, `<algorithm>`, `<cassert>`, `<charconv>`, `<cmath>`, `<cstdint>`, and `<iterator>`, plus `string_literal.h`, `test_macros.h`, and `format.functions.common.h`. It relies on macros and helpers such as `SV`, `STR`, `TEST_STD_VER`, `TEST_HAS_NO_INT128`, `_LIBCPP_VERSION`, and `TEST_HAS_NO_UNICODE` supplied by the surrounding test infrastructure and including translation units.

## Integration points
This is the central reuse point for the listed `format*.pass.cpp` and `format_to*.pass.cpp` files. Its callables let each driver adapt output collection and exception handling without duplicating thousands of expected strings. It also tests libc++-specific internals guarded by `_LIBCPP_VERSION`, including numeric limit diagnostics and output buffer chunking behavior.

## Risks
The header's breadth makes it high blast-radius: a change to one expected value or helper can affect many top-level tests. Exact error strings are libc++-specific and can become stale. Floating-point expected text is sensitive to `to_chars` behavior, NaN sign handling, alternate form, precision, and platform type widths. Full mode is intentionally expensive and may expose internal buffer-size assumptions.

## Test/build signals
There is no standalone `main`; signals come from consumer tests. Partial mode should validate broad API plumbing quickly, while full mode should additionally stress buffer boundaries and every major formatter category. Failures usually appear as exact output mismatches from the driver's `check` callable or exact `std::format_error` diagnostic mismatches from `check_exception`.
