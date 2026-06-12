# Research: sources/linux/arch/arm/lib/copy_page.S

## Purpose
- Implements low-level ARM assembly helpers where calling convention, exception fixup behavior, or instruction selection matter more than a C implementation.

## Important APIs/Data Structures
- Important entry points or macro-generated symbols include copy_page.

## Control Flow
- Control flow is dominated by alignment checks, user-access exception fixups, and loops that return a residual byte count or error code rather than taking a generic page-fault path.

## Dependencies
- Assembly depends on helper macros and ABI declarations from linux/linkage.h, asm/assembler.h, asm/asm-offsets.h, asm/cache.h.

## Integration Points
- Linked into the ARM architecture support libraries and often exported later through `arch/arm/kernel/armksyms.c` for in-kernel consumers and modules.

## Risks
- The main risks are ABI breakage, incorrect exception fixup behavior, and architecture-specific instruction assumptions that only fail on certain CPUs or endianness modes.

## Test/Build Signals
- Build visibility comes from the public `ENTRY()` symbols copy_page.
- Successful assembly and linkage into the ARM support library are the main build signals for this file.
