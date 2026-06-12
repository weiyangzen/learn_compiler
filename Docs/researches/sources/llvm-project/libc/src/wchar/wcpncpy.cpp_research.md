# Research: sources/llvm-project/libc/src/wchar/wcpncpy.cpp

## Purpose
Implements the LLVM libc wide-character entrypoint `wcpncpy`.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(wchar_t *, wcpncpy, (wchar_t *__restrict s1, const wchar_t *__restrict s2, size_t n))`. Supporting data structures include `FILE`, `mbstate_t`, `wchar_t`, `wint_t`, or `size_t` depending on the included type headers.

## Control Flow
Copies at most `n` wide characters, pads with NUL wide characters when the source ends early, and returns the end pointer.

## Dependencies
Direct includes are `src/wchar/wcpncpy.h`, `hdr/types/size_t.h`, `hdr/types/wchar_t.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`.

## Integration Points
Connected to `src/wchar/wcpncpy.h`, shared wchar support helpers, and the wchar CMake entrypoint target.

## Risks
Risks include overlapping buffers, missing NUL terminators, null pointers, and preserving the exact pointer/length return convention required by wide-string APIs.

## Test/Build Signals
Build signals are wchar target compilation and libc tests for `wcpncpy`, including boundary cases for empty strings, terminators, stream failures, or conversion errors as applicable.
