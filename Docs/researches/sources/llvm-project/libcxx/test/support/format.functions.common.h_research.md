# Research: sources/llvm-project/libcxx/test/support/format.functions.common.h

## Purpose
Collects shared utilities for libc++ `<format>` function tests, including character-type helpers, custom formatter probes, parse-call validation, and invalid format-type generators.

## Important APIs/data structures
Macros `STR`, `SV`, and `CSTR` build character-dependent strings through `make_string.h`. `context<CharT>` maps `char` and optionally `wchar_t` to format contexts. `status` is a custom enum with `std::formatter<status, CharT>` supporting hex, uppercase hex, and string output while verifying `parse` was called. `parse_call_validator` and its formatter detect skipped parse calls. `fmt_invalid_types` and `fmt_invalid_nested_types` generate invalid replacement fields.

## Control flow
`formatter<status>::parse` sets a type field and validates the format specifier. `format` throws or aborts if parse was not called, then writes the selected representation. Invalid-type generation filters the known type character set and formats each invalid specifier into a vector.

## Dependencies
Uses `<format>`, ranges, strings, charconv, algorithms, and `make_string.h`; exception behavior is controlled by `TEST_HAS_NO_EXCEPTIONS`.

## Integration points
Used by format tests across papers and character types to validate handle formatter behavior, parsing requirements, and invalid type diagnostics.

## Risks
The file specializes `std::formatter` for test types, so it must be included only in test translation units. `strlen` is used in formatter logic while relying on included headers from the environment.

## Test/build signals
Failures appear as `std::format_error`, custom `parse_function_not_called`, aborts without exceptions, or mismatched invalid specifier sets.
