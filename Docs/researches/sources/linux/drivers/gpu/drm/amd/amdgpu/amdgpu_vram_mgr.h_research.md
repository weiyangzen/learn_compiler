# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.h

## Purpose
`amdgpu_vram_mgr.h` declares the VRAM manager data structures and inline helpers shared by AMDGPU VRAM allocation code and consumers that need block-level information. It wraps TTM resources around `gpu_buddy` blocks and exposes address-block query support.

## Important APIs/Data Structures
- `struct amdgpu_vram_mgr` embeds `ttm_resource_manager`, `gpu_buddy`, a mutex, pending/reserved reservation lists, visible usage counter, default page size, and allocated-resource list.
- `struct amdgpu_vres_task` records PID and command name for an allocation owner.
- `struct amdgpu_vram_block_info` reports a block start, size, and owning task.
- `struct amdgpu_vram_mgr_resource` embeds `ttm_resource`, a block list, allocation flags, list node, and task info.
- Inline helpers return buddy block start, size, clear state, convert `ttm_resource` to AMDGPU VRAM resource, and mark a resource cleared.
- `amdgpu_vram_mgr_query_address_block_info()` is declared for address-to-block lookup.

## Control Flow
The header has only inline conversions and property accessors. `amdgpu_vram_mgr_set_cleared()` mutates a VRAM resource flag after warning if the cleared flag is already present.

## Dependencies
The header depends on Linux `gpu_buddy` and TTM resource types supplied through included or prior headers. Consumers must hold the correct manager locks when walking or mutating lists; the header does not enforce locking.

## Integration Points
The structures are filled by `amdgpu_vram_mgr.c` and consumed by BO memory placement, visible VRAM accounting, debug/reporting paths, and any caller that needs to query which task owns a VRAM address block.

## Risks
The `container_of` conversion assumes every passed `ttm_resource` is an AMDGPU VRAM manager resource. `amdgpu_vram_mgr_set_cleared()` changes resource flags rather than buddy block flags, so callers need to understand which clear state they are checking. Task ownership is sampled at allocation time and may be stale for long-lived resources.

## Test/Build Signals
Build signals are correct struct layout across TTM and VRAM manager users. Runtime signals include successful address block info queries, clear-state propagation after reset handling, visible usage calculations from buddy block sizes, and safe list traversal under `mgr->lock`.
