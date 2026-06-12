# Research: sources/linux/arch/hexagon/include/asm/mem-layout.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/mem-layout.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_HEXAGON_MEM_LAYOUT_H`, `PAGE_OFFSET`, `PHYS_OFFSET`, and `PHYS_OFFSET`.

## Important APIs/Data Structures
Important types or declarations: `enum fixed_addresses`. Important constants/macros: `_ASM_HEXAGON_MEM_LAYOUT_H`, `PAGE_OFFSET`, `PHYS_OFFSET`, `PHYS_PFN_OFFSET`, `ARCH_PFN_OFFSET`, `TASK_SIZE`, `STACK_TOP`, `STACK_TOP_MAX`, `MIN_KERNEL_SEG`, and `VMALLOC_START`. Direct dependencies exposed in the file include `linux/const.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `linux/const.h`. Conditional behavior is gated by `CONFIG_HEXAGON_PHYS_OFFSET`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_HEXAGON_MEM_LAYOUT_H`, `PAGE_OFFSET`, `PHYS_OFFSET`, and `PHYS_PFN_OFFSET` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Important coverage should include configurations gated by `CONFIG_HEXAGON_PHYS_OFFSET`.
