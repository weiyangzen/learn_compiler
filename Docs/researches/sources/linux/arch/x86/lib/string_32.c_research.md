# Research: sources/linux/arch/x86/lib/string_32.c

## Purpose
Provides 32-bit x86 architecture-specific implementations of common string and byte-search primitives using hand-written inline assembly.

## Important APIs/Data Structures
Depending on `__HAVE_ARCH_*` feature macros, the file defines and exports `strcpy`, `strncpy`, `strcat`, `strncat`, `strcmp`, `strncmp`, `strchr`, `strlen`, `memchr`, `memscan`, and `strnlen`. There are no custom structs; the important interface is the libc-style function contract plus the register/memory clobber behavior embedded in the asm blocks.

## Control Flow
Each function is a compact assembly loop built around string instructions such as `lodsb`, `stosb`, `scasb`, `cmpsb`, and `rep movs/scas`. The implementations usually iterate until a null byte, a count underflow, or a comparison mismatch, then normalize the result into the expected C return value.

## Dependencies
Depends on `<linux/string.h>` for declarations and `<linux/export.h>` for symbol export. `__NO_FORTIFY` disables fortified wrappers so the architecture implementation can define the raw routines directly.

## Integration Points
These symbols substitute for generic string helpers on 32-bit x86 when the corresponding `__HAVE_ARCH_*` macros are enabled. Other kernel code links against the standard function names rather than architecture-private entry points.

## Risks
The code is intentionally optimized but hard to audit. Edge-case behavior on zero counts, empty strings, and pointer arithmetic must match the generic contract exactly; any divergence becomes a whole-arch ABI bug.

## Test/Build Signals
No self-tests are present. Build signals are the per-function `#ifdef __HAVE_ARCH_*` guards and `EXPORT_SYMBOL()` annotations, indicating selective inclusion based on architecture capability configuration.
