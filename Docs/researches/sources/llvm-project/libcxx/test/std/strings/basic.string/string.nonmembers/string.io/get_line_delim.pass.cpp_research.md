# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.io/get_line_delim.pass.cpp

## Purpose
This libc++ test validates `std::getline(basic_istream&, basic_string&, charT delim)`. It focuses on delimiter consumption, empty fields between adjacent delimiters, EOF behavior after the last field, and exception-mask handling for both narrow and wide streams.

## Important APIs/Data Structures
The central API is the delimiter-taking `std::getline` overload for `std::basic_string`. The file uses `std::istringstream`, `std::wistringstream`, `std::basic_stringbuf`, `std::basic_istream`, allocator templates, `min_allocator`, and stream state/exception APIs. The delimiter is `'*'` for narrow strings and `L'*'` for wide strings.

## Control Flow
`test_string` first reads from `abc*def**ghij` shaped input and verifies that successive calls produce the two nonempty fields, an empty field for the doubled delimiter, and the final field with EOF. It then runs exception tests where reaching EOF throws under an `eofbit` mask but does not set `failbit`, and where reading from an empty buffer throws under a `failbit` mask and leaves the string empty. `main` runs the template for `std::allocator` and, in C++11+, `min_allocator`.

## Dependencies
The test includes `<string>`, `<sstream>`, and `<cassert>` plus `min_allocator.h` and `test_macros.h`. Wide-character branches are gated by `TEST_HAS_NO_WIDE_CHARACTERS`; exception branches are gated by `TEST_HAS_NO_EXCEPTIONS`.

## Integration Points
This file complements the newline-only `getline` tests and covers the delimiter-specific branch of the string I/O API. It also participates in the same lit localization gate as the other iostream-based string tests.

## Risks
Delimiter extraction can regress by keeping the delimiter in the string, skipping empty fields between adjacent delimiters, or setting `failbit` incorrectly when EOF follows a successful extraction. Exception masks add another risk because the stream must update state and destination before throwing.

## Test/Build Signals
Successful execution means all content and stream-state assertions pass for active allocator and character-type combinations. With exceptions disabled, exception-specific blocks are not compiled. With localization unavailable, the directory-level lit config can mark the test unsupported.
