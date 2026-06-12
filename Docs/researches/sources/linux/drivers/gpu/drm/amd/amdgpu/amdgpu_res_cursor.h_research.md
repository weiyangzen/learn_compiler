# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_res_cursor.h

## Purpose
This header provides inline cursor helpers for walking physical backing ranges inside TTM resources used by AMDGPU. It abstracts VRAM buddy blocks and TTM range-manager nodes into a common `amdgpu_res_cursor` view with current start, segment size, remaining byte count, backing node pointer, and memory type.

## Important APIs/Data Structures
`struct amdgpu_res_cursor` carries the active range state. `amdgpu_res_first` initializes a cursor for a requested byte range. `amdgpu_res_next` advances the cursor by a byte count and rolls to the next backing node when the current segment is exhausted. `amdgpu_res_cleared` reports whether the current VRAM buddy block is marked cleared.

## Control Flow
`amdgpu_res_first` validates the range against `res->size`, stores `res->mem_type`, and switches on memory placement. For `TTM_PL_VRAM`, it walks the VRAM manager buddy block list until the start offset lands inside a block. For `TTM_PL_TT`, `AMDGPU_PL_DOORBELL`, and `AMDGPU_PL_MMIO_REMAP`, it walks contiguous `drm_mm_node` entries. Unsupported or missing resources use a fallback identity range with `node = NULL`. `amdgpu_res_next` decreases `remaining`, advances within the current segment when possible, or moves to the next buddy block/range node and recomputes `start` and `size`.

## Dependencies
The cursor relies on DRM MM, TTM resource/range manager types, AMDGPU VRAM manager helpers, page-shift units for range-manager nodes, and memory placement constants from TTM and AMDGPU.

## Integration Points
Resource walkers for moves, mappings, clears, and CPU/GPU address translation can use these helpers to process discontiguous allocations uniformly. It bridges AMDGPU VRAM buddy allocations and generic TTM range allocations without forcing callers to know the underlying manager.

## Risks
The helpers use `BUG_ON` for invalid requested ranges and over-advancement, so bad callers can crash the kernel. Fallback behavior preserves start/size but cannot expose real backing nodes. The VRAM path assumes list structure and block-size helpers are valid for the resource type. `amdgpu_res_cleared` only returns true for VRAM blocks and false for all other placements.

## Test/Build Signals
Build coverage requires the VRAM manager and TTM headers to provide all referenced helpers and placement constants. Runtime signals include correct iteration across multi-block VRAM allocations, TT allocations with multiple range nodes, fallback resources, and cleared-block checks during memory initialization or migration paths.
