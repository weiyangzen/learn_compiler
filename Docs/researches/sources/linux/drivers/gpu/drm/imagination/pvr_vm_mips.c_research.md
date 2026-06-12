# Research: sources/linux/drivers/gpu/drm/imagination/pvr_vm_mips.c

## Purpose
This file implements MIPS firmware address-space page-table allocation, teardown, and firmware object map/unmap for Rogue PowerVR devices with a MIPS firmware processor.

## Important APIs/Data Structures
- `pvr_vm_mips_init()` allocates and DMA-maps page-table pages, vmaps them as write-combined memory, and records PFN/cache-policy parameters.
- `pvr_vm_mips_fini()` unmaps and frees page-table pages.
- `pvr_vm_mips_map()` writes PTEs for a firmware object into the MIPS page table.
- `pvr_vm_mips_unmap()` clears PTEs and flushes the MMU.
- Internal `get_mips_pte_flags()` composes MIPS EntryLo permission/cache/valid/global bits.

## Control Flow
Initialization computes page-table size from firmware heap size, validates it fits the supported maximum, reads physical bus width, allocates pages, DMA-maps each page, vmaps them, and chooses PFN mask/cache policy based on bus width. Mapping validates firmware-object address range and alignment, derives start/end PFNs, chooses cache policy from BO flags, fetches DMA addresses per page, writes PTEs, and requests MMU flush. On partial failure it clears already written PTEs and executes a flush. Unmap clears the PFN range and flushes synchronously.

## Dependencies
- PowerVR device, firmware MIPS data, GEM, MMU, Rogue MIPS constants, and VM headers.
- DRM managed allocation for device-managed MIPS data.
- Linux DMA mapping, pages, slab, vmalloc/vmap, and error helpers.

## Integration Points
- Firmware object creation/destruction calls map/unmap so MIPS firmware can access firmware heap allocations.
- Firmware device state stores `processor_data.mips_data` for other MIPS firmware setup paths.
- MMU flush helpers ensure firmware-side translation updates become visible.

## Risks
- Page-table size derives from firmware heap metadata; invalid metadata can exceed supported pages or map wrong ranges.
- The unmap end PFN is based on `start + size` and iterates exclusive, while map uses inclusive `end = start + size - 1`; callers must supply page-aligned sizes.
- DMA mapping failures and partial map failures must clear all allocated/mapped resources correctly.
- Cache policy differs above 32-bit physical bus width; wrong feature values can break coherency.

## Test/Build Signals
- Build validates use of MIPS constants and firmware object APIs.
- Runtime signals include `-EINVAL`, `-ENOMEM`, DMA mapping errors, and firmware boot/access failures.
- No dedicated tests are present in the listed files.
