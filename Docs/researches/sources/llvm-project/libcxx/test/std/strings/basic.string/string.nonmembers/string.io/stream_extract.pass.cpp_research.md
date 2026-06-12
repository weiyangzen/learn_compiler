# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.io/stream_extract.pass.cpp

## Purpose
This libc++ test validates nonmember stream extraction `operator>>(basic_istream&, basic_string&)`. It checks whitespace-delimited token extraction, `width()` limiting, EOF/fail behavior after input exhaustion, and exception masks for empty streams.

## Important APIs/Data Structures
The central API is `operator>>` from `std::basic_istream` into `std::basic_string`. The test uses `std::istringstream`, `std::wistringstream`, `std::stringbuf`, stream `peek()`, `width()`, `good()`, `eof()`, `fail()`, `bad()`, and `exceptions()`. It covers allocator templates via `std::allocator` and `min_allocator`.

## Control Flow
The narrow test extracts `a`, `bc`, then a width-limited `def`, and finally `ghij`, checking stream state and next character after each step. It then attempts one more extraction and expects `fail()`. The wide branch repeats the same sequence with wide literals. Exception branches set `failbit` or `eofbit` as throwing masks on an empty stream and assert that `std::ios::failure` is thrown with EOF and fail state but without badbit.

## Dependencies
The file includes `<string>`, `<sstream>`, and `<cassert>`, plus `min_allocator.h` and `test_macros.h`. Wide-character and exception paths are conditional on the libc++ test feature macros.

## Integration Points
This report covers the formatted input side of the string I/O nonmember suite. It interacts with locale-sensitive whitespace classification, so it is covered by the directory's `no-localization` lit gate.

## Risks
Formatted extraction can regress in width handling, whitespace stopping, destination clearing, or iostate sequencing. A subtle bug may consume one character too many after a width-limited extraction, which is why the test checks `peek()`. Exception masks require state updates to be visible even when an exception is thrown.

## Test/Build Signals
A passing run completes all assertions for active allocator and character-type variants. Exception branches are skipped when exceptions are disabled. The directory can be reported unsupported by lit if localization is not available.
