# Research: sources/linux/arch/parisc/include/asm/fixmap.h

## Purpose
Defines the PARISC fixed virtual address slots used for early and special-purpose mappings.

## Important APIs/Data Structures
Named enums: `enum fixed_addresses`. Primary exported declarations: `set_fixmap`, `clear_fixmap`. Important macros/constants: `TMPALIAS_SIZE_BITS`, `TMPALIAS_MAP_START`, `FIXMAP_SIZE`, `FIXMAP_START`, `KERNEL_MAP_START`, `KERNEL_MAP_END`, `PCXL_DMA_MAP_SIZE`, `VMALLOC_START`, `VMALLOC_END`.

## Control Flow
The header establishes compile-time indices and address translation macros; page-table code and early boot mapping paths consume them directly.

## Dependencies
Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Used by page-table allocation, early boot setup, and subsystems that need architecture-reserved virtual slots.

## Risks
Address-space collisions or wrong slot arithmetic can corrupt early mappings in ways that are hard to diagnose.

## Test/Build Signals
Signals are successful paging initialization and any feature that depends on fixed mappings, such as temporary page-table access.
