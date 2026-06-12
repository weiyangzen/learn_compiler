# Research: sources/linux/arch/s390/lib/string.c

## Purpose
This file provides optimized C-level s390 implementations of selected string and memory search/compare functions using architecture string instructions.

## Important APIs/Data Structures
The internal helpers are `__strend()`, `__strnend()`, and `clcle()`. Exported arch overrides include `strlen`, `strnlen`, `strcat`, `strlcat`, `strncat`, `strcmp`, `strstr`, `memchr`, `memcmp`, and `memscan`, each guarded by the corresponding `__HAVE_ARCH_*` macro.

## Control Flow
Most functions are thin wrappers around s390 string instructions (`srst`, `mvst`, `clst`, `clcle`) with small amounts of C glue for bounds handling and return normalization. For example, `strstr()` computes both lengths once and then slides a comparison window using `clcle()`, while `strlcat()` uses helper-derived lengths and falls back to `memcpy()` for the final bounded append.

## Dependencies
It depends on generic Linux string declarations, s390 inline assembly support, and the availability of low-level string instructions exposed through GCC inline asm.

## Integration Points
These functions override generic implementations for s390 builds and are exported for module use. They complement the assembly memory primitives in `mem.S`.

## Risks
Architecture string instructions can be subtle around condition codes and end pointers. Any mismatch between the inline-asm contracts and C wrappers would affect common kernel string behavior broadly. The `__NO_FORTIFY` override also means this file intentionally bypasses fortify wrapping for its own implementation.

## Test/Build Signals
These symbols are part of the default s390 library build. Runtime validation is broad because the kernel relies heavily on these helpers, and generic string API behavior is well exercised during normal operation.
