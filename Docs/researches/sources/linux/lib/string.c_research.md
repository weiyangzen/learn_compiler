# Research: sources/linux/lib/string.c

## Purpose
`string.c` provides generic fallback implementations of core C string and memory primitives for the kernel. Architecture-specific versions can override many functions, and this file is built with `__NO_FORTIFY` so it can supply the raw primitives used by fortified wrappers.

## Important APIs/Data Structures
- String comparison/copy/search exports include `strncasecmp()`, `strcasecmp()`, `strcpy()`, `strncpy()`, `sized_strscpy()`, `stpcpy()`, `strcat()`, `strncat()`, `strlcat()`, `strcmp()`, `strncmp()`, `strchr()`, `strchrnul()`, `strrchr()`, `strnchr()`, `strlen()`, `strnlen()`, `strspn()`, `strcspn()`, `strpbrk()`, `strsep()`, `strstr()`, and `strnstr()`.
- Memory exports include `memset()`, `memset16()`, `memset32()`, `memset64()`, `memcpy()`, `memmove()`, `memcmp()`, `bcmp()`, `memscan()`, `memchr()`, and `memchr_inv()`.
- `sized_strscpy()` uses word-at-a-time helpers and returns `-E2BIG` for truncation or invalid count.

## Control Flow
Most fallback functions are direct byte loops. `sized_strscpy()` uses word-at-a-time reads when alignment and configuration allow, masks bytes after the first NUL, forces destination termination, and reports truncation. `memmove()` selects forward or backward copy based on overlap. `memcmp()` may skip equal whole words on efficient-unaligned architectures, then falls back to byte comparison. `memchr_inv()` builds a repeated-byte 64-bit pattern, aligns the start, scans words, and falls back to byte checks.

## Dependencies
The file depends on ctype helpers, errno, kernel string declarations, unaligned access, page constants, word-at-a-time helpers, endian configuration, and architecture `__HAVE_ARCH_*` feature macros.

## Integration Points
These exports are foundational for most kernel code and are also targets for compiler-emitted libcalls. Fortify wrappers and architecture-specific assembly/C implementations can replace or wrap many of these functions.

## Risks
Because these are low-level primitives, undefined caller behavior such as overlapping `memcpy()` or too-small string destinations can corrupt memory. `strlcat()` uses `BUG_ON(dsize >= count)`, turning misuse into a kernel bug. This source snapshot contains apparent duplicated source lines in `strcat()` and `strsep()`, which are compile-time review risks if this snapshot is intended to build directly.

## Test/Build Signals
Build signals depend heavily on architecture overrides and fortify configuration. Tests should exercise truncation and exact-fit `sized_strscpy()`, overlap in `memmove()`, unaligned `memcmp()`, all search functions with NUL and length bounds, and `memchr_inv()` alignment cases. No dedicated string selftest is included in these listed files.
