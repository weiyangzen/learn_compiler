# Research: sources/linux/arch/powerpc/include/asm/string.h

## Purpose
Architecture string and memory intrinsic declarations, plus KASAN and 64-bit memset specializations for PowerPC. The header comment frames it as __mem variants are used by KASAN to implement instrumented meminstrinsics For files that are not instrumented (e.g. mm/slub.c) we should use not instrumented version of mem* functions.

## Important APIs/Data Structures
Key callable entry points include `strcpy`, `strncpy`, `strlen`, `strcmp`, `strncmp`, `strcat`, `memset`, `memcpy`. Important compile-time constants/macros include `_ASM_POWERPC_STRING_H`, `__HAVE_ARCH_STRNCPY`, `__HAVE_ARCH_STRNCMP`, `__HAVE_ARCH_MEMCHR`, `__HAVE_ARCH_MEMCMP`, `__HAVE_ARCH_MEMSET16`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `strcpy`, `strncpy`, `strlen`, `strcmp`, `strncmp`, `strcat`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_KASAN`, `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`, `CONFIG_PPC64`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `strcpy`, `strncpy`, `strlen`, `strcmp`, `strncmp`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_KASAN`, `CONFIG_CC_HAS_KASAN_MEMINTRINSIC_PREFIX`, `CONFIG_PPC64`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `strcpy`, `strncpy`, `strlen`, `strcmp`.
