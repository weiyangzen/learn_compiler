# Research: sources/gcc/libiberty/snprintf.c

## Purpose
This file provides a minimal fallback implementation of `snprintf` by delegating to `vsnprintf`. It exists so libiberty can supply the standard variadic wrapper on systems where only `vsnprintf` is assumed available or where the build wants a supplemental implementation.

## Important APIs and Data Structures
Exported function:
- `int snprintf(char *s, size_t n, const char *format, ...)`

There are no custom data structures. The only important support type is `va_list`.

## Control Flow
- Start a `va_list`.
- Forward all arguments to `vsnprintf`.
- End the `va_list`.
- Return the integer result from `vsnprintf`.

The file is intentionally just a wrapper and contains no formatting logic itself.

## Dependencies
- Includes `ansidecl.h`, `<stdarg.h>`, and `<stddef.h>`.
- Declares `int vsnprintf(char *, size_t, const char *, va_list);` and relies on the platform or another library object to provide it.

## Integration Points
- Lets callers use `snprintf` consistently through libiberty portability layers.
- It is also used internally by some object backends in this batch when building fixed-width long-name references like `"/%lu"`.

## Risks
- Correctness depends entirely on the underlying `vsnprintf` implementation. The file comment notes that some pre-C99 system libraries get the return value wrong.
- There is no local fallback if `vsnprintf` is missing or nonconforming.

## Test and Build Signals
- This file is pure glue code; the main build signal is whether the surrounding configure logic decides to compile it.
- The embedded documentation calls out pre-C99 return-value quirks, which is a portability signal for downstream tests.
