# Research: sources/linux/tools/include/nolibc/string.h

## Purpose

`string.h` implements nolibc's string and memory helper subset, with weak exported definitions for functions compilers or libgcc may expect in freestanding builds.

## Important APIs and Data Structures

Important APIs include `memcmp()`, `memmove()`, `memcpy()`, `memset()`, `memchr()`, `strchr()`, `strcmp()`, `strcpy()`, `strlen()`, `strnlen()`, `strdup()`, `strndup()`, `strlcat()`, `strlcpy()`, `strrchr()`, and related string routines later in the file.

## Control Flow

Memory helpers use simple loops, with `memmove()` selecting copy direction for overlap. Weak exported versions are skipped when an architecture header defines `NOLIBC_ARCH_HAS_*`. `strlen()` includes compiler barriers to prevent recursive builtin substitution in unoptimized freestanding builds, and optimized builds can use a constant-string macro path.

## Dependencies

The header includes `nolibc.h`, `arch.h`, and `std.h`, and forward-declares `malloc()` for duplication helpers.

## Integration Points

It is included by `stdio.h`, `stdlib.h`, `crt.h` consumers, and the nolibc umbrella. Architecture headers can override key memory primitives for performance or ABI reasons.

## Risks

The implementations prioritize small freestanding correctness over optimized libc behavior. Pointer comparisons in `memmove()` and compiler builtin interactions are subtle, especially with optimization disabled.

## Test and Build Signals

Signals include overlap tests for `memmove()`, zero-length memory operations, string length/copy/concat boundary tests, duplication allocation failure paths, and builds where compiler-emitted `memcpy`, `memset`, or `strlen` symbols resolve internally.
