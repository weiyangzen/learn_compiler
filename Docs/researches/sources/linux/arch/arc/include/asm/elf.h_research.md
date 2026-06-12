# Research: sources/linux/arch/arc/include/asm/elf.h

## Purpose
Declares the ARC architecture interface built around `EM_ARC_INUSE` and `R_ARC_32`.

## Important APIs/Data Structures
- Macros/constants such as `EM_ARC_INUSE`, `R_ARC_32`, `R_ARC_32_ME`, `R_ARC_32_PCREL`, `ELF_ARCH`, and `ELF_CLASS`: compile-time contract exported by this header.
- Included headers `linux/types.h`, `linux/elf-em.h`, and `uapi/asm/elf.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ISA_ARCOMPACT` and `CONFIG_CPU_BIG_ENDIAN` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/types.h`, `linux/elf-em.h`, and `uapi/asm/elf.h`.
- Configuration coupling: `CONFIG_ISA_ARCOMPACT` and `CONFIG_CPU_BIG_ENDIAN`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `EM_ARC_INUSE`, `R_ARC_32`, and `R_ARC_32_ME`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCOMPACT` and `CONFIG_CPU_BIG_ENDIAN`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
