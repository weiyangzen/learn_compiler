# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv44.c

## Purpose
Implements the NV44 VMM backend, whose PTE format packs four 27-bit page addresses across four 32-bit words. It also allocates dummy pages used when partially unmapping packed entries.

## Important APIs/Data Structures
Exports `nv44_vmm_new`. Internal helpers include `nv44_vmm_pgt_fill`, packed DMA/SGL/PTE writers, unmap logic, a 4 KiB PGT descriptor with 0x80000 allocation size, and `nv44_vmm_flush`.

## Control Flow
Mapping handles unaligned leading/trailing PTE groups by read-modify-writing a four-word block, then writes aligned groups directly. Unmap fills missing entries with `vmm->null`. Constructor allocates 16 KiB coherent dummy pages after the common NV04-style VMM allocation.

## Dependencies
Depends on NV04 validation/constructor helper, DMA coherent allocation, timer polling, and `vmm.h`.

## Integration Points
Supplies the chipset-specific backend for NV44-style packed PTE hardware. The `vmm->null` address is used by packed fill/unmap paths.

## Risks
Packed bit manipulation is fragile; off-by-one or partial-group bugs corrupt neighboring PTEs. Dummy page allocation failure is tolerated with a warning, leaving null address zero.

## Test/Build Signals
Build requires NV04 helpers. Runtime signals include partial map/unmap tests at non-four-entry boundaries, dummy-page allocation logs, and successful flush polling on `0x100808`.
