# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm200.c

## Purpose
Implements the Maxwell GM200 VMM backend, adding sparse PTE/PDE support, selectable 16/17-bit big-page construction, and join flags for 64 KiB big-page mode over the GF100 base.

## Important APIs/Data Structures
Exports GM200 descriptor arrays, `gm200_vmm_join_`, `gm200_vmm_new_`, `gm200_vmm_new`, and `gm200_vmm_new_fixed`. Descriptor callbacks include sparse handling for SPT, LPT, and PGD levels.

## Control Flow
Sparse PTE/PDE callbacks fill invalid entries with VOL/VOL_BIG markers. `gm200_vmm_new_` unpacks `gm200_vmm_v0.bigpage`, selects the 16- or 17-bit function table, then calls `nvkm_vmm_new_`. The fixed constructor falls back to FB-page selection through `gf100_vmm_new_`.

## Dependencies
Depends on GF100 PTE/PDE, validation, flush, part, and invalidation helpers plus GK104 LPT invalidation. NVIF GM200 argument headers define constructor ABI.

## Integration Points
Provides descriptor arrays reused by GM20B. `gm200_vmm_join_` layers extra instance-memory flags before calling `gf100_vmm_join_`.

## Risks
Constructor behavior differs between explicit `bigpage` and fixed paths. Sparse encodings are hardware-specific and easy to confuse with ordinary invalid entries.

## Test/Build Signals
Build requires GF100 and GK104 VMM symbols. Runtime signals include valid sparse map/unmap behavior, explicit 16/17 big-page creation, and correct instance memory bit 11 for 64 KiB page mode.
