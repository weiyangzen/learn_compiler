# Research: sources/linux/tools/include/linux/string.h

## Purpose

`string.h` layers Linux-style string and memory helper declarations on top of the C library for tools builds. It gives kernel-derived code familiar helper names while using host libc where possible.

## Important APIs/Data Structures

Declared helpers include `memdup()`, `argv_split()`, `argv_free()`, `strtobool()`, `str_error_r()`, `strreplace()`, `skip_spaces()`, `strim()`, `remove_spaces()`, `memchr_inv()`, and `memparse()`. Inline helpers are `strstarts()` and `str_ends_with()`. `strscpy` is aliased to `strcpy`. On glibc builds, `strlcpy()` is declared with diagnostic suppression for redundant declarations.

## Control Flow

The inline helpers use libc `strncmp()`, `strlen()`, and `strcmp()`. The rest of the functions are out-of-line declarations whose behavior is provided elsewhere in the tools tree.

## Dependencies

The header includes `<linux/types.h>` for `size_t`, `bool`, and annotations, then includes the host `<string.h>`. It conditionally uses compiler version checks and `__GLIBC__`/`__UCLIBC__`.

## Integration Points

It integrates Linux utility helpers with host builds, especially command-line parsing, boolean parsing, whitespace cleanup, size parsing, and memory duplication used by perf and other tools.

## Risks

`#define strscpy strcpy` removes Linux `strscpy()` truncation semantics and can be unsafe if callers assume bounded copying. Libc differences around `strerror_r()` and `strlcpy()` declarations can also affect portability.

## Test/Build Signals

Signals include clean builds on glibc and uClibc-like environments, unit tests for boolean parsing, argument splitting/freeing, whitespace trimming, suffix/prefix checks, `memparse()` units, and `memchr_inv()` detection.
