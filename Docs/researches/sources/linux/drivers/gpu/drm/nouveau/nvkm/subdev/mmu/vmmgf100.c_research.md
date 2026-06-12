# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgf100.c

## Purpose
Implements the Fermi-class nouveau virtual memory manager backend. It defines PTE/PDE encoding, TLB invalidation, map argument validation, instance-memory join/part handling, and 16/17-bit big-page VMM constructors.

## Important APIs/Data Structures
Key exports are `gf100_vmm_pgt_*`, `gf100_vmm_pgd_pde`, `gf100_vmm_valid`, `gf100_vmm_flush`, `gf100_vmm_join_`, `gf100_vmm_new_`, and `gf100_vmm_new`. Important structures are `nvkm_vmm_func`, `nvkm_vmm_desc`, `nvkm_vmm_desc_func`, `nvkm_vmm_map`, and `nvkm_mmu_pt`. The descriptor arrays model SPT/LPT plus PGD layouts for 4 KiB and big pages.

## Control Flow
Mapping routes through descriptor callbacks into DMA/SGL/MEM iterators, which call `gf100_vmm_pgt_pte` to write 64-bit PTEs. Validation unpacks `gf100_vmm_map_v0` or versionless args, resolves aperture/kind/compression tags, and prepares `map->type`, `map->next`, and `map->ctag`. Flush locks the MMU mutex, optionally writes the PDB address, submits an invalidate command, and polls completion.

## Dependencies
Depends on `vmm.h`, FB page-size selection, LTC compression tag clearing, timer polling, NVIF map argument ABI headers, and memory target helpers. It also relies on lower-level `nv04_vmm_new_`.

## Integration Points
Used by later GK/GM variants as a shared implementation. Instance-memory joins write PDB base/limit fields consumed by channels and BAR contexts. `invalidate_pdb` is overridden by GP100 for wider PDB addresses.

## Risks
Incorrect kind/compression handling can map compressed memory with invalid tags. Flush timeout or wrong aperture bits can leave stale translations. `WARN_ON` paths indicate unsupported memory targets but do not always recover beyond returning errors.

## Test/Build Signals
Build coverage comes from nouveau MMU objects that reference GF100 symbols. Runtime signals include successful VMM construction for both FB big-page sizes, valid map ioctl arguments, compression tag allocation, and no MMU invalidate timeout logs.
