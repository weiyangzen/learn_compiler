# Research: sources/linux/arch/powerpc/xmon/nonstdio.h

## Purpose
This header declares xmon’s lightweight console I/O functions and aliases standard-style `printf`/`putchar` calls to the xmon-specific implementations.

## Important APIs/data structures
- `EOF` macro defined as `(-1)`.
- Function declarations:
  - `xmon_set_pagination_lpp()`
  - `xmon_start_pagination()`
  - `xmon_end_pagination()`
  - `xmon_putchar()`
  - `xmon_puts()`
  - `xmon_gets()`
  - `xmon_printf()` with `__printf(1, 2)` checking
- Macros:
  - `#define printf xmon_printf`
  - `#define putchar xmon_putchar`

## Control flow
- No executable logic; it redirects call sites at preprocess time to the xmon-specific I/O backend.

## Dependencies
- Assumes kernel `__printf` annotation support.
- Implementations live in `nonstdio.c`.

## Integration points
- Included by `ppc-dis.c` and other xmon sources to reuse standard-style print call syntax without libc.

## Risks
- Macro replacement of `printf`/`putchar` can surprise readers and tools if included broadly.
- It deliberately defines `EOF` locally, which can conflict if mixed with standard headers in non-kernel contexts.

## Test/build signals
- Build signal is successful compile-time resolution of the xmon I/O symbols.
- Runtime behavior depends entirely on `nonstdio.c`.
