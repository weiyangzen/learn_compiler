# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/test4.pass.cpp

## Purpose
This test validates the overload of `std::regex_replace` that takes a `std::string` input and a `const char*` replacement format, returning a new string.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, string-literal format arguments, and flags `format_sed`, `format_no_copy`, and `format_first_only`.

## Control Flow
`main` repeats six replacement scenarios over `"555-1234, 555-2345, 555-3456"`. Expected strings cover default `$&` substitution, sed treatment of `$&`, sed `&` substitution, omitted unmatched text with no-copy, only the first replacement, and only the first replacement with no copied unmatched text.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`.

## Integration Points
This complements `test3.pass.cpp` by covering C-string format overload resolution while still using `std::string` input. It shares behavior with the standard replacement format parser.

## Risks
The C-string format path must stop at the correct terminator and not require `std::string` format metadata. Misinterpreting `$&` under `format_sed` would show in this test.

## Test/Build Signals
This runtime `.pass.cpp` test passes when all returned strings exactly match the expected outputs for each replacement flag combination.
