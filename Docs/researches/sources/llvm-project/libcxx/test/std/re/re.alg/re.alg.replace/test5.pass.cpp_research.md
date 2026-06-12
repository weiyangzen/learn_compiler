# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/test5.pass.cpp

## Purpose
This test validates the overload of `std::regex_replace` that takes a `const char*` input and a `std::string` replacement format, returning `std::basic_string<char>`.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, C-string input, `std::string` format arguments, and flags `format_sed`, `format_no_copy`, and `format_first_only`.

## Control Flow
Six scoped cases apply the same phone-number regex to a C-string phone book. The assertions verify default full-match substitution, sed formatting distinctions, replacement-only output with no-copy, first-match-only replacement, and first-only plus no-copy.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. Input text is a local null-terminated array.

## Integration Points
This covers source-string overload resolution for raw character pointers while preserving the string-format code path. It ensures C-string inputs are measured correctly and feed the shared replacement engine.

## Risks
Raw input pointers can expose incorrect string length discovery or accidental inclusion of the null terminator. Behavior must remain consistent with the `std::string` input overloads.

## Test/Build Signals
This runtime `.pass.cpp` test passes when the returned strings match the expected replacement outputs for all tested formatting modes.
