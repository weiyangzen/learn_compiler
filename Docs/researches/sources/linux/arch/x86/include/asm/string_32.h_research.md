# Research: sources/linux/arch/x86/include/asm/string_32.h

## Purpose
Provides a declaration-heavy architecture header for x86 optimized string and memory operations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `strcmp`, `strncmp`, `strlen`, `memcpy`, `memmove`, `memcmp`, `memchr`, `strnlen`, `memset`, `memscan`, `strcpy`, `strncpy`, ...
- Notable macros/constants: `_ASM_X86_STRING_32_H`, `__HAVE_ARCH_STRCPY`, `__HAVE_ARCH_STRNCPY`, `__HAVE_ARCH_STRCAT`, `__HAVE_ARCH_STRNCAT`, `__HAVE_ARCH_STRCMP`, `__HAVE_ARCH_STRNCMP`, `__HAVE_ARCH_STRCHR`, `__HAVE_ARCH_STRLEN`, `__HAVE_ARCH_MEMCPY`, `memcpy`, `__HAVE_ARCH_MEMMOVE`, ...

## Control Flow
The header exposes entry points such as `strcmp`, `strncmp`, `strlen`, `memcpy`, `memmove` that other x86 code calls as part of its runtime path. Inline helpers like `__memcpy`, `__constant_memcpy`, `__memset_generic`, `memset16`, `memset32` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_STRING_32_H`, `__HAVE_ARCH_STRCPY`, `__HAVE_ARCH_STRNCPY`, `__HAVE_ARCH_STRCAT` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.

## Integration Points
- Acts as the call boundary for implementation units that provide `strcmp`, `strncmp`, `strlen`, `memcpy`.

## Risks
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere string_32.h is included.
- Link/build signal: providers and callers of `strcmp`, `strncmp`, `strlen`, `memcpy` must still agree on prototypes and calling convention.
