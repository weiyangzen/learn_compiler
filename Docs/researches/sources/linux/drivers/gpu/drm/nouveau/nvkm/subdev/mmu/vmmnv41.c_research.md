# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv41.c

## Purpose
Implements the NV41 VMM backend with 32-bit PTEs and an explicit TLB flush sequence. It extends the NV04 constructor model without a page-directory header.

## Important APIs/Data Structures
Exports `nv41_vmm_new`. Internal callbacks encode addresses as `addr >> 7` plus valid bit, define a 4 KiB PGT descriptor with 17 index bits, and provide `nv41_vmm_flush`.

## Control Flow
DMA/SGL mapping writes contiguous 32-bit entries. Flush locks the MMU mutex, writes `0x100810`, polls for a completion bit, clears the register, and unlocks.

## Dependencies
Depends on NV04 validation/constructor helper, timer polling, and `vmm.h` macros for PTE writes/fills.

## Integration Points
Used for NV41-family MMU construction through the common public constructor shape. Shares argument validation with NV04.

## Risks
Flush completion depends on polling a magic register value with a 2-second timeout. Address shift and increment constants are hardware-specific and cannot be generalized.

## Test/Build Signals
Build requires `nv04_vmm_valid` and `nv04_vmm_new_`. Runtime signals include successful map/unmap of 4 KiB host pages and no flush timeouts on `0x100810`.
