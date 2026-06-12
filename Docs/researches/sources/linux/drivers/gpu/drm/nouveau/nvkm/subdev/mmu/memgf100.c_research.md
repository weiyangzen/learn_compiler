# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memgf100.c

## Purpose
Implements GF100-class VRAM memory allocation and BAR1 user mapping semantics.

## Important APIs/Data Structures
APIs are `gf100_mem_new()` and `gf100_mem_map()`. Mapping unpacks `gf100_mem_map_v0` into a `gf100_vmm_map_v0` with read-only and kind fields; allocation unpacks `gf100_mem_v0` for contiguity.

## Control Flow
Mapping allocates a BAR1 VMA from `nvkm_bar_bar1_vmm()`, maps memory with `nvkm_memory_map()`, and returns CPU IO address/size relative to `NVKM_BAR1_FB`. Allocation chooses `NVKM_RAM_MM_NORMAL` when display/compression flags are requested, otherwise `NVKM_RAM_MM_MIXED`, then calls `nvkm_ram_get()`.

## Dependencies
Depends on `mem.h`, `core/memory.h`, `subdev/bar.h`, `subdev/fb.h`, GF100 NVIF class/interface headers, and unpack helpers.

## Integration Points
Bound into GF100 and later MMU function tables as `.mem.vram` and `.mem.umap`; used by `umem.c` to create/map user memory objects.

## Risks
BAR1 VMA leaks are possible if callers do not release `pvma` after failed or completed mappings. Type selection assumes `mmu->type[type]` flags are correctly constructed by MMU base.

## Test/Build Signals
Build signal is linkage from GF100+ MMU files. Runtime signals include successful BAR1 mappings with correct kind/RO arguments and expected VRAM heap selection.
