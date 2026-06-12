# Research: sources/gcc/libstdc++-v3/testsuite/std/format/formatter/requirements.cc

## Purpose
Validates formatter-specialization availability rules and the special-member properties of formatter types returned through `format_context::formatter_type`.

## Important APIs/Data Structures
Key pieces are `std::format_context::formatter_type<T>`, user-defined `std::formatter<color>`, and the disabled formatter cases for `char8_t`, `wchar_t`, `const int`, and the unspecialized `err` type.

## Control Flow
`test_specializations` formats supported values, then uses `static_assert`s to check constructibility, copyability, and assignability of formatter types for enabled and disabled categories before `main` runs the helper.

## Dependencies
It includes `<format>` and `testsuite_hooks.h`, with optional `char8_t` branches gated by `_GLIBCXX_USE_CHAR8_T`.

## Integration Points
This is a central conformance test for how libstdc++ exposes formatter specializations and disables unsupported ones.

## Risks
Formatter disablement rules are subtle and evolve with defect reports, so this file is sensitive to wording changes and to implementation shortcuts around cv-qualified types.

## Test/Build Signals
The runtime format checks plus the compile-time formatter-type assertions together form the test signal.
