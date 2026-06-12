# Research: sources/gcc/libgo/go/internal/bytealg/bytealg.c

## Purpose
This file implements gccgo-specific C backends for `internal/bytealg` primitives. It provides low-level byte-slice and string comparison and search helpers using libc or builtin memory routines, with exported Go symbol names.

## Important APIs/Data Structures
Core functions are `Compare`, `IndexByte`, `IndexByteString`, `Index`, and `IndexString`, each exported via `__asm__` to names in `internal/bytealg`. The important data structures are `struct __go_open_array` and `String`, which carry pointer-plus-length representations for Go slices and strings.

## Control Flow
`Compare` computes the minimum length, optionally `memcmp`s shared prefixes, then falls back to length comparison. `IndexByte` and `IndexByteString` delegate to `memchr`, while `Index` and `IndexString` use `memmem`, with a local `goMemmem` fallback when the platform lacks `HAVE_MEMMEM`.

## Dependencies
The file depends on `<string.h>`, `<stddef.h>`, libgo runtime headers `runtime.h` and `array.h`, and compiler builtins like `__builtin_memcmp` and `__builtin_memchr`. It also depends on `GOSYM_PREFIX` and gccgo's ABI for Go slice and string representations.

## Integration Points
These functions are called from Go standard-library internals that need efficient byte searching without writing architecture-specific assembly for gccgo. They sit on hot paths for string and byte-slice operations, so correctness and performance both matter.

## Risks
Off-by-one mistakes in pointer arithmetic or length handling would surface as incorrect search results or memory bugs. The `memmem` fallback is simple and portable, but performance or edge-case behavior can diverge from libc implementations if not tested carefully.

## Test/Build Signals
The explicit exported symbol mappings to `internal_1bytealg.*` show this file is part of the runtime-support boundary between C and Go. Conditional `HAVE_MEMMEM` support and use of builtins indicate it is expected to build across multiple libc environments while preserving Go-visible semantics.
