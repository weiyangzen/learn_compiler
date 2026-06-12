# Research: sources/gcc/libstdc++-v3/testsuite/std/format/fill.cc

## Purpose
Checks parsing acceptance for fill characters in format specs, including UTF-8 multibyte fill characters when Unicode execution encoding is enabled.

## Important APIs/Data Structures
Important APIs are `std::vformat`, `std::make_format_args`, and a program-defined `std::formatter<MyStringView, char>` used to force handle-based argument storage through the same parsing path.

## Control Flow
`is_format_string_for` returns a boolean by catching `std::format_error`, `test_fill` probes several fill-character spellings for a given argument type, and `main` runs that helper for an integer, a string view, and the custom formatter-backed string-view type.

## Dependencies
It depends on `<format>`, `testsuite_hooks.h`, and the `UNICODE_ENC` compile-time option supplied by the testsuite driver.

## Integration Points
This file isolates one part of the format-spec parser and checks that the parser accepts or rejects fill syntax according to the active execution encoding.

## Risks
Expected results intentionally vary with encoding support, so failures can be environment-specific; because it only checks parse success, it does not validate rendered output.

## Test/Build Signals
The test runs in `c++20` mode and passes if every `VERIFY` around `is_format_string_for` returns the expected boolean.
