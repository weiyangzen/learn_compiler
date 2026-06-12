# Research: sources/linux/lib/kasprintf.c

## Purpose
This file implements kernel `asprintf`-style helpers that allocate formatted strings using kernel allocation flags. It also provides a constant-string optimized variant for cases where a format can be reused without copying.

## Important APIs and Data Structures
- `kvasprintf(gfp_t gfp, const char *fmt, va_list ap)` allocates and fills a formatted string.
- `kvasprintf_const()` returns a `kstrdup_const()` result for literal strings or `%s`, otherwise delegates to `kvasprintf()`.
- `kasprintf()` is the variadic wrapper around `kvasprintf()`.
- Return values must be freed with `kfree()` for `kasprintf()`/`kvasprintf()` and `kfree_const()` for `kvasprintf_const()` callers.

## Control Flow
`kvasprintf()` copies the `va_list`, calls `vsnprintf(NULL, 0, ...)` to compute the required length, allocates `first + 1` bytes using `kmalloc_track_caller()`, then formats into the buffer. It warns if the second `vsnprintf()` length differs from the first. `kvasprintf_const()` avoids formatting when there is no percent sign or when the whole format is exactly `%s`.

## Dependencies
The implementation depends on standard kernel varargs, slab allocation, string helpers, type definitions, and symbol export headers.

## Integration Points
`kobject_set_name_vargs()` in `kobject.c` uses `kvasprintf_const()` to allocate object names efficiently. Any kernel subsystem needing allocated formatted text can consume these exported helpers.

## Risks
Callers must pass a reusable `va_list` correctly; `kvasprintf()` consumes the original list only during the final formatting. If the formatted output changes between the length and formatting passes, a warning is emitted and the returned string may reflect the second pass. `kvasprintf_const()` requires matching cleanup with `kfree_const()`.

## Test/Build Signals
There are no local tests. Build coverage comes from exported symbol users. Runtime signals include allocation failure returning `NULL` and a WARN on inconsistent `vsnprintf()` results.
