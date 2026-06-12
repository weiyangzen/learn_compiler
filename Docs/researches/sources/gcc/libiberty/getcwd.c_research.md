# Research: sources/gcc/libiberty/getcwd.c

## Purpose
Provides a fallback `getcwd` implementation on systems that only expose `getwd`.

## Important APIs/Data Structures
Exports `getcwd(char *buf, size_t len)`. No custom data structures are used.

## Control Flow
The implementation calls `getwd` into a fixed local buffer, checks whether the resulting path fits within `len`, optionally allocates a destination buffer when `buf` is `NULL`, then copies the string out.

## Dependencies
Depends on `config.h`, `getwd`, `errno`, `malloc`, and string routines. It assumes `MAXPATHLEN` exists or falls back to `1024`.

## Integration Points
Acts strictly as a portability shim so higher-level code can call `getcwd` even on older hosts.

## Risks
It inherits the weaknesses of `getwd`, including a fixed intermediate buffer and legacy API semantics. The caller-provided `len` must already be large enough; unlike modern `getcwd`, this fallback does not discover the needed size dynamically.

## Test/Build Signals
This file is only relevant on platforms lacking a native `getcwd`. Regression risk is mostly in error propagation and edge-case path lengths.
