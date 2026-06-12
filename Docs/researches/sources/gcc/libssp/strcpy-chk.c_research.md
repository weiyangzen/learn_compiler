# Research: sources/gcc/libssp/strcpy-chk.c

## Purpose
Implements `__strcpy_chk`, the checked runtime backend for fortified `strcpy`.

## Important APIs/data structures
- `char *__strcpy_chk(char *dest, const char *src, size_t slen)`.
- Computes `strlen(src)` before copying.
- Uses `memcpy(dest, src, len + 1)` and `__chk_fail()`.

## Control flow
The wrapper measures the source string length excluding the terminator. If `len >= slen`, there is not enough room for the string plus null terminator, so it aborts. Otherwise it copies the payload and terminator in one `memcpy` call and returns `dest`.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, `<string.h>`, and `__chk_fail()` from `ssp.c`.

## Integration points
`ssp/string.h` rewrites fortified `strcpy` calls to the checked builtin form that can resolve here. This implementation is the canonical string-copy pattern that `stpcpy-chk.c` extends.

## Risks
As with any `strlen`-based wrapper, safety depends on `src` being a valid terminated string. The bound check only covers destination capacity; it does not protect against invalid source pointers.

## Test/build signals
Successful cases copy the string and terminator exactly once. Overflow tests should confirm that destinations whose bound equals the source length abort, because an extra byte is required for `'\0'`.
