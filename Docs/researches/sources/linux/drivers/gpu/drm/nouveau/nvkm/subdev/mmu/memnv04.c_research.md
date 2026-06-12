# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv04.c

## Purpose
Implements NV04-class VRAM memory allocation and simple BAR1 physical mapping.

## Important APIs/Data Structures
APIs are `nv04_mem_new()` and `nv04_mem_map()`. The map path only validates versioned args and returns BAR1 base plus the memory address; it sets `*pvma = ERR_PTR(-ENODEV)` because no BAR VMM allocation is used.

## Control Flow
Allocation unpacks versioned args, selects normal VRAM for mappable types or NOMAP VRAM otherwise, and calls `nvkm_ram_get()` with contiguous allocation. Mapping returns the full memory size and physical BAR1 offset.

## Dependencies
Depends on `mem.h`, `core/memory.h`, `subdev/fb.h`, `nvif/if000b.h`, and unpack helpers.

## Integration Points
Bound into NV04/NV41/NV44 MMU tables. Used by user memory objects when those MMU generations create or map VRAM.

## Risks
No VMA object is returned for BAR mapping, so unmap paths must tolerate `ERR_PTR(-ENODEV)`. Mappability is entirely derived from MMU type flags.

## Test/Build Signals
Build signal is linkage to NV04-family MMU tables. Runtime signal is correct BAR1 address reporting for early VRAM objects.
