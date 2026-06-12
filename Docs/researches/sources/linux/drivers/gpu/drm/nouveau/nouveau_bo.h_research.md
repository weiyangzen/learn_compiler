# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo.h

## Purpose
Defines Nouveau's buffer-object wrapper and the public BO management surface used by GEM, TTM, channels, display, dmem, and copy-engine migration code.

## Important APIs/Data Structures
`struct nouveau_bo` embeds `struct ttm_buffer_object`, TTM placement arrays, mapping state, GEM root/reservation state, VMA list, GPU offset, tile/kind/compression/page metadata, and legacy tile-region tracking. Inline helpers include `nouveau_bo`, `nouveau_bo_fini`, and `nvbo_kmap_obj_iovirtual`. Prototypes cover allocation/init/new, pin/unpin, map/unmap, placement, MMIO-safe reads/writes, fence attachment, validation, CPU/device sync, IO reserve LRU, convenience `new_pin/new_map/new_map_gpu`, and per-generation move engine functions.

## Control Flow
Callers allocate and initialize BOs through `nouveau_bo_new` or convenience helpers, then reserve/pin/map as needed. TTM callbacks use the same structure for placement and migration. Hardware copy dispatch is abstracted behind function prototypes implemented by generation-specific files.

## Dependencies
Includes DRM GEM and TTM buffer/placement headers and forward-declares Nouveau channel, client, DRM, fence, and VMA types. Register field macros at the end depend on DRF-style macros being visible through including contexts.

## Integration Points
This header is the shared contract between `nouveau_bo.c`, GEM code, channel push-buffer allocation, display framebuffer layout lookup, dmem VRAM chunk allocation, and copy implementations such as `nouveau_bo0039.c` through `nouveau_boa0b5.c`.

## Risks
The structure mixes TTM state, GEM sharing state, GPUVA/VMA mapping state, and hardware tiling metadata; field ownership depends heavily on reservation locking and TTM callback ordering. The `placements[3]` capacity assumes only VRAM, GART, and CPU domains. Inline mapped IO helpers warn if used on non-IOMEM mappings.

## Test/Build Signals
Compile coverage should include every file that includes this header, especially generations with all move prototypes. Runtime validation comes from GEM creation, pin/unpin accounting, mmap access through `nouveau_bo_rd32/wr32`, and migration paths invoking the declared copy hooks.
