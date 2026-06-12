# Research: sources/llvm-project/libcxx/src/support/win32/support.cpp

## Purpose
Provides Win32 compatibility implementations of POSIX-style `mbsnrtowcs` and `wcsnrtombs`.

## Important APIs/Data Structures
Defines global `mbsnrtowcs` and `wcsnrtombs`. They use `mbrtowc`, `wcrtomb_s`, `mbstate_t`, source and destination counters, and Windows `errno_t` status values.

## Control Flow
`mbsnrtowcs` converts one multibyte character at a time and updates `*src` only when `dst` is non-null. `wcsnrtombs` converts each wide character with `wcrtomb_s`, tracks remaining byte space, handles null terminators, and maps nonzero status to `errno`.

## Dependencies
Uses C stdarg, stddef, stdio, stdlib, string, and wide-character headers.

## Integration Points
Used by Windows locale support and libc++ code expecting POSIX conversion functions.

## Risks
POSIX compatibility around null destination, incomplete sequences, output pointer updates, and `wcrtomb_s` size conventions is subtle.

## Test/Build Signals
Signals include Win32 builds and conversion tests for null destination, invalid input, incomplete input, null terminators, and small output buffers.
