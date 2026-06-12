# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_libc.cpp

## Purpose
`sanitizer_libc.cpp` implements a small interceptor-safe subset of libc string, memory, conversion, and zero-checking functions. Sanitizer runtimes use these helpers instead of intercepted libc functions.

## Important APIs/Data Structures
Extern C builtin replacements are `__sanitizer_internal_memcpy`, `__sanitizer_internal_memmove`, and `__sanitizer_internal_memset`. Other important APIs include `internal_memchr`, `internal_memrchr`, `internal_memcmp`, string copy/compare/search helpers, wide-string helpers, `internal_simple_strtoll`, `internal_atoll`, and `mem_is_zero`.

## Control Flow
Most functions are straightforward loops over bytes or characters. `internal_memmove` chooses forward or backward copy based on overlap. `internal_memset` has an aligned 16-byte fast path and a volatile byte loop to avoid compiler replacement with libc `memset`. `internal_simple_strtoll` parses decimal with overflow clamping.

## Dependencies
The file defines `SANITIZER_COMMON_NO_REDEFINE_BUILTINS`, then includes `sanitizer_allocator_internal.h`, `sanitizer_common.h`, and `sanitizer_libc.h`. `internal_strdup` allocates through `InternalAlloc`.

## Integration Points
The header aliases `internal_memcpy`, `internal_memmove`, and `internal_memset` to these exported replacements. Flag parsing, report formatting, path handling, and many sanitizer internals rely on these functions to avoid recursion into intercepted libc.

## Risks
The implementations intentionally cover only sanitizer needs, not every libc edge case. `internal_simple_strtoll` only supports base 10 and does not set errno. `internal_strdup` uses sanitizer internal allocation and ownership is manual. Performance is acceptable for runtime internals but not always libc-grade.

## Test/Build Signals
Unit tests should compare behavior with libc for normal cases, overlap cases, truncating string copies, decimal conversion, overflow, empty strings, wide strings, and `mem_is_zero` on aligned and unaligned ranges.
