# Research: sources/gcc/libssp/strncat-chk.c

## Purpose
Provides `__strncat_chk`, a checked implementation of `strncat` that limits appended source bytes to `n` while ensuring the destination buffer remains terminated within its bound.

## Important APIs/data structures
- `char *__strncat_chk(char *dest, const char *src, size_t n, size_t slen)`.
- Uses a byte budget `slen`, a saved base pointer `s`, and an unrolled four-byte copy fast path when `n >= 4`.
- Calls `__chk_fail()` on any budget exhaustion.

## Control flow
The function first scans `dest` to its terminator while decrementing `slen`. After restoring the current terminator slot, it appends up to `n` bytes from `src`. For larger `n`, it copies four bytes per loop iteration with per-byte bounds checks and early return on source termination. It then handles the remainder one byte at a time. If `n` bytes are consumed before a source terminator appears, it ensures there is still room to append a final `'\0'`.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, optional `<string.h>`, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/string.h` maps fortified `strncat` calls to `__builtin___strncat_chk`, which resolves to this symbol in libssp. This file is one of the more behavior-rich wrappers because it reimplements libc logic rather than simply forwarding after a single size comparison.

## Risks
Correctness depends on subtle bookkeeping of the remaining `slen` budget across the destination scan, unrolled append path, and forced final terminator insertion. Bugs here would be off-by-one sensitive. The routine also assumes `dest` starts as a valid terminated string within bounds.

## Test/build signals
Runtime tests should cover appending a short terminated source, truncating after exactly `n` bytes with an added terminator, exhausting the destination during the initial scan, and overflowing during both the unrolled and scalar append paths.
