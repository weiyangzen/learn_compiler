# Research: sources/llvm-project/libc/test/src/__support/char_vector_test.cpp

## Purpose
This file tests `CharVector`, a dynamically growing null-terminated character buffer.

## Important APIs/Data Structures
The tested type is `LIBC_NAMESPACE::CharVector`. The API surface includes default construction, `length`, `append(char)`, and `c_str`.

## Control Flow
Tests construct an empty vector, append short, medium, and long string literals one character at a time, and compare `c_str()` plus length against expected data. Medium and long cases check length before or after each append to verify growth accounting.

## Dependencies
It depends on `char_vector.h` and the unit test framework.

## Integration Points
`CharVector` is an internal support container for code that needs incremental string construction without relying on the C++ standard library.

## Risks
The tests do not cover allocation failure, embedded null insertion, move/copy behavior, or mutation after reading `c_str`. The long test validates growth over 1000 characters but with repeated predictable data.

## Test/Build Signals
Passing indicates empty initialization, appending across growth thresholds, maintained length, and null-terminated string access work for representative sizes.
