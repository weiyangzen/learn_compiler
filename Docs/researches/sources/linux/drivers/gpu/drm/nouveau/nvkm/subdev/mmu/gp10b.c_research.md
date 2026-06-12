# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gp10b.c

## Purpose
Defines GP10B MMU configuration with GP100-style VMM layout and a GM20B fallback controlled by `GP100MmuLayout`.

## Important APIs/Data Structures
`gp10b_mmu` uses 47-bit DMA, GF100 class IDs, `.mem.umap = gf100_mem_map`, `gp10b_vmm_new`, and `gm200_mmu_kind()`.

## Control Flow
Constructor falls back to `gm20b_mmu_new()` when `GP100MmuLayout` is disabled, otherwise constructs the GP10B table.

## Dependencies
Depends on `mem.h`, `vmm.h`, `core/option.h`, and `nvif/class.h`.

## Integration Points
Integrates Tegra Pascal MMU with common MMU/VMM APIs and a compatibility layout option.

## Risks
No `.mem.vram` constructor is provided. Layout option mismatch can cause page-table incompatibilities with firmware or userspace expectations.

## Test/Build Signals
Build signal is linkage to GP10B VMM, GM20B fallback, and GM200 kind helper. Runtime signal is expected fallback behavior from cfg option.
