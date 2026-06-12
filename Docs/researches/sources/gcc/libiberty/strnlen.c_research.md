# Research: sources/gcc/libiberty/strnlen.c

## Purpose
Implements a portable `strnlen` for targets that do not ship the libc routine.

## Important APIs/Data Structures
Sole API: `size_t strnlen (const char *s, size_t maxlen)`.

## Control Flow
It performs a simple counted loop from `0` to `maxlen - 1`, breaking on the first NUL byte and returning the number of bytes inspected before that break. If no NUL is seen, it returns `maxlen`.

## Dependencies
Includes `config.h` and `stddef.h`; no other runtime dependencies are used.

## Integration Points
Consumed directly by `strndup.c` and `xstrndup.c`, and generally useful for bounded string processing in portability code.

## Risks
The implementation is intentionally simple and unoptimized; callers on very long buffers get linear scans.

## Test/Build Signals
No in-file tests or build rules are present. Its use by the duplication helpers is the main integration signal.
