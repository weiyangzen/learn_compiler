# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/locale-specific_form.pass.cpp

## Purpose
This large runtime test validates the locale-specific `L` formatting form across the public formatting APIs. It covers `format`, `vformat`, `format_to`, `vformat_to`, `format_to_n`, and `formatted_size`, both with explicit locales and with the active global locale.

## Important APIs/Data Structures
The file defines custom `numpunct<CharT>` facets that use `yes`/`no`, `_` as thousands separator, `#` as decimal point, and a nonuniform grouping pattern. It also defines optional Unicode boolean names through `numpunct_unicode`. The two `test` overloads are central harnesses: one uses the current global locale and one passes an explicit `std::locale`.

## Control Flow
The harness formats each expected case through all six API families and asserts identical output or size. `test_bool` checks localized boolean names and padding. `test_integer` checks decimal, binary, octal, and hexadecimal grouping plus alignment and zero-padding. The floating-point section fans out by presentation type, precision, and character type, then `test_floating_point` runs those cases for floating types.

## Dependencies
The file includes `<format>`, `<iostream>`, `<vector>`, and helper headers for string construction, locale names, format test utilities, and assertion diagnostics. It requires `locale.en_US.UTF-8`, localization support, and floating-point formatting support.

## Integration Points
This is an end-to-end integration test for locale-sensitive formatting. It ensures global locale and explicit locale selection produce the correct `numpunct` effects across direct string-returning APIs, output-iterator APIs, truncating APIs, and size-only APIs.

## Risks
The test is sensitive to platform locale availability and is marked expected-fail on Android-related locale limitations. Its breadth means failures can be hard to localize, especially where one locale facet behavior affects many API variants.

## Test/Build Signals
The file is C++20-only, unsupported without localization, requires `en_US.UTF-8`, is disabled for a GCC always-inline issue, and `XFAIL`s when floating-point `to_chars` is missing. Runtime assertions across all API families are the main signal.
