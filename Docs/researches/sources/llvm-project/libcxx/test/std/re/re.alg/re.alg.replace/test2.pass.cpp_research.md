# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/test2.pass.cpp

## Purpose
This test validates the output-iterator overload of `std::regex_replace` where the replacement format is a `const char*`.

## Important APIs/Data Structures
The important APIs are `std::regex_replace`, `std::regex`, `cpp17_output_iterator<char*>`, `bidirectional_iterator<const char*>`, `base(r)`, and regex replacement flags `format_sed`, `format_no_copy`, and `format_first_only`.

## Control Flow
`main` creates a phone-number regex and applies it to the same C-string input in six scoped cases. It writes into a fixed buffer, asserts the returned iterator base, and checks the produced text for default `$&`, sed `$&`, sed `&`, no-copy, first-only, and first-only plus no-copy modes.

## Dependencies
The file includes `<regex>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
This is the `const char*` format counterpart to the string-format output-iterator test. It ensures overload resolution and format traversal do not depend on `std::string` storage.

## Risks
Pointer format strings can expose termination and length errors that string formats hide. The returned output iterator must still point exactly past the last emitted character.

## Test/Build Signals
This runtime `.pass.cpp` test passes when the output buffer and returned iterator match the expected results for each replacement flag combination.
