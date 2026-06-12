# Research: sources/linux/arch/x86/include/asm/string_64.h

## Purpose
Provides a declaration-heavy architecture header for x86 optimized string and memory operations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `memcpy`, `__memcpy`, `memset`, `__memset`, `memmove`, `__memmove`, `memcmp`, `strlen`, `strcmp`, `__memcpy_flushcache`, `memset16`, `memset32`, ...
- Notable macros/constants: `_ASM_X86_STRING_64_H`, `__HAVE_ARCH_MEMCPY`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMSET16`, `__HAVE_ARCH_MEMSET32`, `__HAVE_ARCH_MEMSET64`, `__HAVE_ARCH_MEMMOVE`, `__HAVE_ARCH_MEMCPY_FLUSHCACHE`

## Control Flow
The header exposes entry points such as `memcpy`, `__memcpy`, `memset`, `__memset`, `memmove` that other x86 code calls as part of its runtime path. Inline helpers like `memset16`, `memset32`, `memset64`, `memcpy_flushcache` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_STRING_64_H`, `__HAVE_ARCH_MEMCPY`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMSET16` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/jump_label.h`, `linux/kmsan_string.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `memcpy`, `__memcpy`, `memset`, `__memset`.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere string_64.h is included.
- Link/build signal: providers and callers of `memcpy`, `__memcpy`, `memset`, `__memset` must still agree on prototypes and calling convention.
