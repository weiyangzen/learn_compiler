# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/test_exception.h

## Purpose

This helper centralizes exception testing for format parser tests. It verifies that a parser throws `std::format_error` with an exact diagnostic string while remaining usable inside constexpr-oriented test code.

## Important APIs/Data Structures

The public API is `template <class Parser, class CharT> constexpr void test_exception(std::string_view what, const CharT* fmt)`. When exceptions are enabled and the call is not constant-evaluated, it delegates to `detail::test_exception`.

The detail helper constructs `std::basic_format_parse_context<CharT>`, calls `Parser{}.parse(parse_ctx)`, catches `std::format_error`, and uses `LIBCPP_ASSERT(e.what() == what)` for exact-message checking.

## Control Flow

With exceptions enabled, the non-constexpr helper expects `Parser{}.parse` to throw. If parsing returns normally or throws a different exception, control reaches `assert(false)`. If a `std::format_error` is caught with the expected message, the helper returns.

The constexpr wrapper skips the throwing path during constant evaluation to avoid instantiating non-constexpr assertion machinery. With exceptions disabled, it silences unused-parameter warnings.

## Dependencies

The file includes `<format>` and `<string_view>`. It relies on `assert`, `LIBCPP_ASSERT`, `TEST_HAS_NO_EXCEPTIONS`, and `std::is_constant_evaluated`; those are expected to be supplied by surrounding test infrastructure and included headers.

## Integration Points

Parser-specific format tests include this helper to check negative parse cases without duplicating exception boilerplate. It integrates with libc++'s exact diagnostic testing convention and with constexpr tests that share the same helper call sites.

## Risks

Exact `what()` comparisons are intentionally strict and can fail after diagnostic wording changes even when the exception type is correct. The helper only validates behavior outside constant evaluation, so constexpr parse failure behavior must be covered separately if required.

## Test/Build Signals

Passing tests compile in the active exception configuration and either observe the expected `std::format_error` message or compile out the check when exceptions are disabled. A failed runtime assertion indicates no throw, wrong exception handling, or changed diagnostic text.
