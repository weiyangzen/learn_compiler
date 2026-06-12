# Research: sources/llvm-project/libc/src/__support/CPP/stringstream.h

## Purpose
Provides a fixed-buffer output stream for simple string formatting without dynamic allocation.

## Important APIs/Data Structures
Defines `StringStream` over `span<char>`, `ENDS`, `str`, `operator<<` for `string_view`, integral types, floating-point compile-time rejection, C strings, chars, and error reporting.

## Control Flow
Writes bytes sequentially until the backing span is full; short writes set an internal error flag. Integral values are converted through `IntegerToString`.

## Dependencies
Depends on `span`, `string_view`, `type_traits`, integer-to-string support, and config.

## Integration Points
Used where libc support code needs to compose diagnostics or small strings into caller-provided storage.

## Risks
Floating-point streaming intentionally fails to compile. `str()` returns written bytes and only includes a terminator if explicitly streamed.

## Test/Build Signals
CMake target `stringstream`; tests should cover overflow error state, null terminator handling, and integral formatting.
