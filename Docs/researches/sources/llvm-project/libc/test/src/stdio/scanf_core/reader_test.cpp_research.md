# Research: sources/llvm-project/libc/test/src/stdio/scanf_core/reader_test.cpp

## Purpose
This file tests the scanf `StringReader`, especially sequential reads and pushback through `ungetc`.

## Important APIs/data structures
The primary type is `LIBC_NAMESPACE::scanf_core::StringReader`. Its tested methods are the constructor, `getc()`, and `ungetc(int)`. `LIBC_NAMESPACE::cpp::string_view` is included but not materially used by the assertions in this file.

## Control flow
`Constructor` simply instantiates a reader over a local character buffer. `SimpleRead` reads `"abc"` including the null terminator. `ReadAndReverse` reads part of `"abcDEF123"`, pushes several characters back, verifies rereading from the pushed-back position, repeats with a shorter pushback, then pushes back the whole string and verifies a full reread.

## Dependencies
The test depends on `src/stdio/scanf_core/string_reader.h`, LLVM libc string view support, and the unit test framework.

## Integration points
`StringReader` is the input abstraction used by scanf core conversion tests and string-backed public scanning APIs. Correct `getc`/`ungetc` behavior is necessary for failed matches, width-limited scans, and parser/converter lookahead.

## Risks
The constructor tests use an intentionally oversized buffer length and do not check bounds behavior. Pushback assertions assume the caller pushes back matching characters in reverse order; mismatched pushback behavior is not explored.

## Test/build signals
The CMake target is `reader_test`. Passing signals that the string reader supports forward reads and multi-character pushback as expected by scanf core.
