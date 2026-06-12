# Research: sources/gcc/libiberty/xstrndup.c

## Purpose
Provides a fail-fast bounded string duplication helper using libiberty allocation macros.

## Important APIs/Data Structures
Public API: `char *xstrndup (const char *s, size_t n)`. It depends on `strnlen`, `XNEWVEC`, and `memcpy`.

## Control Flow
The function computes `len = strnlen(s, n)`, allocates `len + 1` bytes with `XNEWVEC`, writes a NUL terminator, copies `len` bytes from `s`, and returns the new buffer.

## Dependencies
Includes `config.h`, string headers, `ansidecl.h`, and `libiberty.h`.

## Integration Points
This is the fail-fast bounded analogue of `xstrdup`, and it reuses the local `strnlen` compatibility layer when necessary.

## Risks
Allocation failure aborts the process through `xmalloc`. Like `strndup.c`, it does not attempt explicit overflow checking on `len + 1`.

## Test/Build Signals
No direct tests are present. Its relationship to `strnlen.c` and `xmalloc.c` is the main integration signal.
