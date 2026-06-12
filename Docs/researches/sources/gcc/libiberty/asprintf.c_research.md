# Research: sources/gcc/libiberty/asprintf.c

## Purpose
This file provides the variadic `asprintf` wrapper when the host system lacks one. It allocates formatted output into caller-owned heap memory by delegating the real work to `vasprintf`.

## Important APIs/data structures
- `asprintf(char **buf, const char *fmt, ...)` is the only exported routine.
- It forwards the call through a `va_list` to `vasprintf`.

## Control flow
The function initializes a `va_list`, calls `vasprintf(buf, fmt, ap)`, stores the returned status, ends the varargs traversal, and returns the status unchanged. Allocation, formatting, and failure handling are intentionally delegated to `vasprintf`.

## Dependencies
- Includes `config.h`, `ansidecl.h`, and `libiberty.h`.
- Requires a compatible `vasprintf` symbol, which `libiberty` can also provide via another compatibility source.
- Uses `<stdarg.h>` only for variadic forwarding.

## Integration points
- `Makefile.in` lists `asprintf.o` under `CONFIGURED_OFILES`, meaning it is compiled into the library only if configure decides the platform needs a replacement.
- This file is part of the `asprintf`/`vasprintf`/`xasprintf` formatting stack used throughout GNU tooling for safe string construction.

## Risks
- Correctness is entirely dependent on the `vasprintf` implementation selected at link time.
- The API gives ownership of the allocated buffer to the caller, so misuse can leak memory.
- There is no added validation around `buf` or `fmt`; it is a thin compatibility shim.

## Test/build signals
- `Makefile.in` has an explicit compile rule for `asprintf.o` and includes it in `testlib.a`.
- The texinfo-style comment documents expected semantics, which is also consumed by the documentation generation path in the makefile.
