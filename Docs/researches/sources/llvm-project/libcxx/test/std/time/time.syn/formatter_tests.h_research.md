# Research: sources/llvm-project/libcxx/test/std/time/time.syn/formatter_tests.h

## Purpose
Provides shared helpers for chrono formatter tests. It centralizes output comparison, locale-aware formatting, exception checking, and broad invalid chrono-specifier coverage.

## Important APIs/Data Structures
Defines `STR` and `SV` conversion macros, `format_context<CharT>`, `check`, locale overloads of `check`, `check_exception`, `check_invalid_type`, and `check_invalid_types`. The helpers use `std::format`, `std::vformat`, `std::make_format_args`, `std::set`, and `test_format_string`.

## Control Flow
Individual tests call `check` for expected output or `check_invalid_types` with a set of valid specifiers. `check_invalid_type` dynamically constructs `"{:%...}"`, accepts valid entries, and otherwise delegates to `check_exception`.

## Dependencies
Depends on libc++ test support headers: `assert_macros.h`, `concat_macros.h`, `make_string.h`, `string_literal.h`, `test_format_string.h`, and `test_macros.h`.

## Integration Points
Used by formatter tests in `time.syn` to keep diagnostic formatting consistent across `char` and `wchar_t`. It abstracts locale and no-wide-character differences for the test suite.

## Risks
The invalid-specifier table encodes exact diagnostic strings, so implementation wording changes can break tests. The valid set supplied by each caller must match that chrono type precisely.

## Test/Build Signals
Header-only helper; build failures indicate missing format context support, string conversion support, or incompatible test-format-string plumbing.
