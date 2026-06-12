# Research: sources/linux/arch/parisc/include/asm/sparsemem.h

## Purpose
Supplies PARISC sparsemem geometry constants such as physical-address width and section size.

## Important APIs/Data Structures
Important macros/constants: `ASM_PARISC_SPARSEMEM_H`, `MAX_PHYSMEM_BITS`, `SECTION_SIZE_BITS`.

## Control Flow
Compile-time memory model constants only; sparsemem initialization code consumes them during boot.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Used by the generic sparse memory subsystem when configured for PARISC.

## Risks
Incorrect geometry leads to unusable memory sections or missing high memory.

## Test/Build Signals
Signals are correct sparsemem initialization and accurate reporting of physical memory sections.
