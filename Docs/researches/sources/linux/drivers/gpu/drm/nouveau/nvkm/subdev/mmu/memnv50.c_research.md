# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv50.c

## Purpose
Implements NV50-class VRAM memory allocation and BAR1 VMM-backed mapping.

## Important APIs/Data Structures
APIs are `nv50_mem_new()` and `nv50_mem_map()`. Mapping unpacks RO/kind/compression into `nv50_vmm_map_v0`; allocation unpacks bank-swizzle and contiguity options.

## Control Flow
Mapping obtains a BAR1 VMA at 4 KiB page size, reports BAR1 resource address plus VMA address, and maps memory into BAR1 through `nvkm_memory_map()`. Allocation chooses VRAM kind `0x02` for bank-swizzled or `0x01` otherwise and calls `nvkm_ram_get()`.

## Dependencies
Depends on `mem.h`, `core/memory.h`, `subdev/bar.h`, `subdev/fb.h`, NV50 interface/class headers, and unpack helpers.

## Integration Points
Bound into NV50/G84/MCP77 MMU tables and used by user memory mapping through `umem.c`.

## Risks
If `nvkm_memory_map()` fails after BAR1 VMA allocation, callers must release the VMA. Bank-swizzle kind selection must remain compatible with `nv50_mmu_kind()`.

## Test/Build Signals
Build signal is linkage to NV50-family MMU tables. Runtime signals include valid BAR1 VMA allocation and correct comp/kind mapping arguments.
