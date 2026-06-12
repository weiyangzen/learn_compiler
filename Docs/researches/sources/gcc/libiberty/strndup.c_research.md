# Research: sources/gcc/libiberty/strndup.c

## Purpose
Provides a bounded string duplication helper for hosts missing `strndup`.

## Important APIs/Data Structures
Public API: `char *strndup (const char *s, size_t n)`. It depends on `strnlen`, `malloc`, and `memcpy`.

## Control Flow
The function computes `len = strnlen(s, n)`, allocates `len + 1` bytes, writes an explicit NUL terminator, and copies only the `len` content bytes. It returns `0` on allocation failure.

## Dependencies
Includes `ansidecl.h` and `stddef.h`, then references `strnlen`, `malloc`, and `memcpy`.

## Integration Points
This helper pairs naturally with the local `strnlen.c` fallback and serves callers that need truncating duplication without fatal allocation behavior.

## Risks
Allocation failure is soft, so callers must check the return value. The implementation assumes `strnlen` has the expected semantics and does not attempt overflow checking on `len + 1`.

## Test/Build Signals
No direct tests are provided in the listed files. The function is a straightforward bounded analogue of `strdup.c`.
