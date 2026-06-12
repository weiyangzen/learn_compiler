# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/test6.pass.cpp

## Purpose
This test validates the overload of `std::regex_replace` that takes both a `const char*` input and a `const char*` replacement format, returning a new `basic_string<char>`.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, raw input and format pointers, and replacement flags `format_sed`, `format_no_copy`, and `format_first_only`.

## Control Flow
`main` performs six replacement cases over the phone-book string. It asserts exact returned strings for default `$&`, sed `$&` literal output, sed `&` match substitution, no-copy behavior, first-only behavior, and the combined first-only/no-copy case.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. There are no iterator helper dependencies.

## Integration Points
This is the raw-pointer overload coverage for both input and format. It ties C-string length handling, replacement-format parsing, and returned-string construction together.

## Risks
The overload must neither overrun raw pointers nor treat null terminators as input. It must also produce results consistent with the `std::string` overloads tested in neighboring files.

## Test/Build Signals
This runtime `.pass.cpp` test passes when every returned string exactly matches the expected text for all replacement flag combinations.
