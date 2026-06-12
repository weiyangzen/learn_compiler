# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/test3.pass.cpp

## Purpose
This test validates the overload of `std::regex_replace` that takes a `std::string` input and a `std::string` replacement format, returning a new string.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, and replacement flags `format_sed`, `format_no_copy`, and `format_first_only`.

## Control Flow
`main` constructs the same phone-number regex and input string in each scoped case. It compares the returned string for default `$&` substitution, sed-mode `$&` literal behavior, sed-mode `&` substitution, no-copy replacement-only output, first-only replacement, and first-only plus no-copy.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. No iterator test support is needed because the overload returns a `std::string`.

## Integration Points
It exercises the convenience overload that builds and returns an output string internally. This connects the shared replacement engine with allocator/string-return behavior.

## Risks
String-return overloads can diverge from iterator overloads if they use a separate buffering path. Flag combinations must preserve the same output semantics as lower-level overloads.

## Test/Build Signals
This runtime `.pass.cpp` test passes if every returned string exactly equals the expected replacement output for the tested flag modes.
