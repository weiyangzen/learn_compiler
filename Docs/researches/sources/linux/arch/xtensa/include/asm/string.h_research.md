# Research: sources/linux/arch/xtensa/include/asm/string.h

## Purpose
- Supplies Xtensa-specific string and memory primitive overrides, using inline assembly for common string ops and architecture-provided out-of-line `mem*` routines.

## Important APIs/Data Structures
- Inline implementations of `strcpy`, `strncpy`, `strcmp`, and `strncmp`.
- Architecture symbols `memset`, `__memset`, `memcpy`, `__memcpy`, `memmove`, and `__memmove` plus KASAN redirection macros.

## Control Flow
- The inline string routines use byte-load/store loops and explicit register constraints instead of generic C implementations.
- When KASAN is enabled but a file is not instrumented, macro remapping forces callers onto the non-instrumented `__mem*` variants to avoid sanitizer recursion.

## Dependencies
- Depends on Xtensa inline assembly support and external optimized `mem*` implementations elsewhere in the arch tree.

## Integration Points
- Included by generic kernel code that wants arch-optimized string primitives on Xtensa.

## Risks
- Inline assembly string code is correctness-critical and easy to break with register-constraint or termination mistakes.
- The KASAN/fortify interaction is subtle; removing the macro overrides can reintroduce sanitizer or builtin mismatch issues.

## Test/Build Signals
- Build signal is successful compilation under normal, KASAN, and fortify configurations.
- Runtime signals are correct string semantics and no sanitizer-only corruption regressions.
