# Research: sources/gcc/libstdc++-v3/testsuite/std/format/functions/size.cc

## Purpose
Checks `std::formatted_size` for narrow and wide format strings, including escaped-brace cases.

## Important APIs/Data Structures
The main API is `std::formatted_size`; the file also uses `std::is_same_v` to confirm the return type is `std::size_t`.

## Control Flow
`test` and `test_wchar` each compute sizes for empty strings, plain literals, escaped braces, and replacement fields, and `main` runs both helpers.

## Dependencies
It depends on `<format>`, `<string>`, and `testsuite_hooks.h`.

## Integration Points
This is a small runtime check for the sizing half of the formatting API family.

## Risks
Coverage is intentionally basic and does not probe locale, precision, or user-defined formatter cases.

## Test/Build Signals
The file passes if all `VERIFY` comparisons on returned sizes succeed and the return-type `static_assert` holds.
