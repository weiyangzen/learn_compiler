# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gk20a.c

## Purpose
Defines GK20A MMU configuration for Tegra-style devices that use GF100 mapping semantics but do not expose a VRAM allocation constructor through the mem class.

## Important APIs/Data Structures
`gk20a_mmu` has 40-bit DMA, GF100 MMU/MEM/VMM classes, `.mem.umap = gf100_mem_map`, `gk20a_vmm_new`, `gf100_mmu_kind`, and `kind_sys = true`.

## Control Flow
Constructor calls `nvkm_mmu_new_()`. Common memory creation for VRAM is limited because `.mem.vram` is not supplied, while user mapping can use `umap`.

## Dependencies
Depends on `mem.h`, `vmm.h`, and `nvif/class.h`.

## Integration Points
Integrates GK20A address-space support while reflecting platform memory differences from discrete GPUs.

## Risks
Missing `.mem.vram` is intentional but means callers must not request unsupported VRAM allocations through this path. Incorrect target/type exposure would produce allocation failures.

## Test/Build Signals
Build signal is linkage to `gk20a_vmm_new` and GF100 map/kind helpers. Runtime signal is valid VMM operation without discrete VRAM allocation support.
