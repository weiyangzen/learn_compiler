# Research: sources/linux/arch/mips/include/asm/jazzdma.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It sits in performance-sensitive low-level paths where the header content directly shapes generated code.

## Important APIs/Data Structures
Key structs include `struct VDMA_PGTBL_ENTRY`. Typedef aliases include `frame`. Exported entry points include `vdma_alloc()`, `vdma_free()`, `vdma_phys2log()`, `vdma_log2phys()`, `vdma_stats()`, `vdma_enable()`, `vdma_disable()`, `vdma_set_mode()`. The macro surface is anchored by `VDMA_PAGESIZE`, `VDMA_PGTBL_ENTRIES`, `VDMA_PGTBL_SIZE`, `VDMA_PAGE_EMPTY`, `VDMA_PAGE`, `VDMA_OFFSET`, `JAZZ_R4030_CHNL_MODE`, `JAZZ_R4030_CHNL_ENABLE`, `JAZZ_R4030_CHNL_COUNT`, `JAZZ_R4030_CHNL_ADDR`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `vdma_alloc()`, `vdma_free()`, `vdma_phys2log()`, `vdma_log2phys()`, `vdma_stats()`, `vdma_enable()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
DMA subsystem code and bus-specific drivers depend on these mappings and helper contracts.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 88 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
