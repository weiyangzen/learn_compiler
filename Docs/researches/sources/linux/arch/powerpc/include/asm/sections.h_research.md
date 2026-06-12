# Research: sources/linux/arch/powerpc/include/asm/sections.h

## Purpose
PowerPC-specific linker-section symbols and helpers for identifying patch sites, interrupt text, and kernel TOC boundaries. The header comment frames it as Patch sites This assumes the kernel is never compiled -mcmodel=small or the total .toc is always less than 64k.

## Important APIs/Data Structures
Key callable entry points include `kernel_toc_addr`, `BUILD_BUG`, `volatile`, `overlaps_interrupt_vector_text`, `overlaps_kernel_text`. Important data structures or enums include `func_desc`. Important compile-time constants/macros include `_ASM_POWERPC_SECTIONS_H`. Its direct include surface ties it to `linux/elf.h`, `linux/uaccess.h`, `asm-generic/sections.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `kernel_toc_addr`, `BUILD_BUG`, `volatile`, `overlaps_interrupt_vector_text`, `overlaps_kernel_text`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `linux/elf.h`, `linux/uaccess.h`, `asm-generic/sections.h`. Conditional compilation is visibly shaped by `CONFIG_HAVE_FUNCTION_DESCRIPTORS`, `CONFIG_PPC_POWERNV`, `CONFIG_PPC_KERNEL_PCREL`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `kernel_toc_addr`, `BUILD_BUG`, `volatile`, `overlaps_interrupt_vector_text`, `overlaps_kernel_text`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_HAVE_FUNCTION_DESCRIPTORS`, `CONFIG_PPC_POWERNV`, `CONFIG_PPC_KERNEL_PCREL`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `kernel_toc_addr`, `BUILD_BUG`, `volatile`, `overlaps_interrupt_vector_text`.
