# Research: sources/linux/arch/sh/kernel/sh_ksyms_32.c

## Purpose
Exports core 32-bit SH low-level routines and memory symbols for modules.

## Important APIs/Data Structures
- Exported symbols: `memchr`, `memcpy`, `memset`, `memmove`, `__copy_user`, `__udelay`, `__ndelay`, `__const_udelay`, `strlen`, `csum_partial`

## Control Flow
The file is declarative: it emits EXPORT_SYMBOL entries for libc-like routines, delay helpers, checksum helpers, page copy/clear helpers, and selected low-memory PFN globals, plus macro-driven exports of assembly routines.

## Dependencies
- Included headers indicate dependencies on `linux/module.h`, `linux/string.h`, `linux/uaccess.h`, `linux/delay.h`, `linux/mm.h`, `asm/checksum.h`, `asm/sections.h`.

## Integration Points
Provides the module-visible symbol surface that lets loadable code reuse essential SH runtime helpers without reimplementing them.

## Risks
The main risk is ABI drift. Removing or renaming an export breaks existing modules, and exporting the wrong symbol name can be hard to diagnose until module load time.

## Test/Build Signals
- Build signal is the linker symbol table containing the expected exports. Runtime signals are successful module loads that depend on these low-level helper symbols.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
