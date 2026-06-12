# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.io/get_line.pass.cpp

## Purpose
This libc++ test validates the non-delimited `std::getline(basic_istream&, basic_string&)` overload. It checks normal newline-terminated extraction, EOF handling, exception-mask behavior, and failure when a string with a tiny maximum size cannot hold the whole line.

## Important APIs/Data Structures
The main API is `std::getline` with a lvalue stream and a `std::basic_string` destination. The test templates over character type, allocator, stream type, and stream buffer type. It uses `std::basic_stringbuf`, libc++ `non_buffering_streambuf`, `min_allocator`, `tiny_size_allocator`, and stream state APIs such as `good()`, `eof()`, `fail()`, `bad()`, `exceptions()`, and `rdstate()`.

## Control Flow
The primary template reads three newline-separated lines, asserting that each extracted string matches the expected text and that the stream reaches EOF only on the final extraction. Exception cases set `eofbit` or `failbit` in the exception mask and confirm that `std::ios::failure` is thrown while the destination string still contains the extracted data. `test_alloc` runs the template for ordinary and non-buffering stream buffers for `char` and optionally `wchar_t`. `test_tiny_allocator` feeds lines longer than `max_size()` and expects `failbit` plus truncation to `max_size()`.

## Dependencies
The file includes `<cassert>`, `<sstream>`, and `<string>`, and uses libc++ helpers `make_string.h`, `min_allocator.h`, `stream_types.h`, and `test_macros.h`. Wide-character coverage is gated by `TEST_HAS_NO_WIDE_CHARACTERS`; allocator coverage is gated by `TEST_STD_VER`.

## Integration Points
This is part of the string nonmember I/O suite and is gated by the local lit configuration requiring localization. It exercises the interaction between `basic_string` growth, stream buffer extraction, and iostate reporting, which is shared by other stream-based string operations.

## Risks
Incorrect implementations can mishandle EOF after a final unterminated line, clear the destination at the wrong time, fail to set `failbit` on max-size exhaustion, or throw before preserving extracted characters. Non-buffering streambuf coverage is important because algorithms that assume buffered access can pass ordinary `stringstream` cases while failing custom stream buffers.

## Test/Build Signals
A passing test has no output and all assertions succeed. Exception branches run only when exceptions are enabled. The tiny allocator cases must leave `failbit` set and the string equal to the input prefix of length `max_size()`. Lit may mark the directory unsupported when localization is unavailable.
