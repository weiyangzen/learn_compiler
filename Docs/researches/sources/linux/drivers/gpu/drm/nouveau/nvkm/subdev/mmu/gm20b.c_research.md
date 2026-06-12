# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gm20b.c

## Purpose
Defines GM20B MMU configuration for Tegra Maxwell with GM200-style VMM constructors and GF100 mapping, but no VRAM allocation constructor.

## Important APIs/Data Structures
Two tables, `gm20b_mmu` and `gm20b_mmu_fixed`, differ by `gm20b_vmm_new` versus `gm20b_vmm_new_fixed`. Both use 40-bit DMA, GF100 classes, `.mem.umap = gf100_mem_map`, and `gm200_mmu_kind()`.

## Control Flow
Constructor selects fixed layout when `device->fb->page` is set, otherwise normal layout, then calls `nvkm_mmu_new_()`.

## Dependencies
Depends on `mem.h`, `vmm.h`, `subdev/fb.h`, and `nvif/class.h`.

## Integration Points
Integrates GM20B platform MMU with common Nouveau user objects and GM200-style address-space layouts.

## Risks
Like GK20A, missing `.mem.vram` means VRAM allocation must not be exposed incorrectly. Fixed-layout selection depends on FB state being initialized.

## Test/Build Signals
Build signal is linkage to GM20B VMM constructors and GM200 kind helper. Runtime signal is successful layout selection and mapping on GM20B.
