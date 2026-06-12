# Research: sources/linux/drivers/gpu/drm/radeon/radeon_object.c

## Purpose
This file implements Radeon buffer object management on top of TTM/GEM. It creates and destroys BOs, derives placement from Radeon memory domains, maps/unmaps CPU access, pins/unpins GPU placement, validates BO lists for command submission, manages legacy surface registers for tiling, handles move/fault notifications, and attaches fences.

## Important APIs/data structures
- `radeon_bo_create()`, `radeon_bo_ref()`, and `radeon_bo_unref()` manage BO lifetime.
- `radeon_ttm_placement_from_domain()` converts Radeon GEM domains into TTM placements.
- `radeon_bo_kmap()` and `radeon_bo_kunmap()` manage kernel CPU mappings.
- `radeon_bo_pin_restricted()`, `radeon_bo_pin()`, and `radeon_bo_unpin()` control fixed GPU placement and accounting.
- `radeon_bo_list_validate()` validates command-submission BO lists and records GPU offsets/tiling.
- `radeon_bo_set_tiling_flags()`, `radeon_bo_get_tiling_flags()`, `radeon_bo_check_tiling()`, and `radeon_bo_get_surface_reg()` manage tiling state and surface registers.
- `radeon_bo_move_notify()`, `radeon_bo_fault_reserve_notify()`, and `radeon_bo_fence()` integrate TTM moves, CPU faults, VM invalidation, and DMA reservations.

## Control flow
Creation aligns size, chooses TTM BO type, initializes the embedded GEM object, filters unsupported cache flags, derives placement, and validates through TTM under the memory-clock lock. Pinning rejects userptr BOs, handles already-pinned objects, prevents VRAM migration for shared dma-bufs, constrains visible VRAM when needed, validates, pins, and updates VRAM/GART pin counters. BO-list validation locks all objects with `drm_exec`, uses a VRAM-pressure threshold to avoid excessive moves per IB, validates each unpinned object, and stores submission metadata. Tiling checks allocate or clear surface registers depending on VRAM placement and movement. Fault notification moves invisible VRAM BOs into visible VRAM or GTT for CPU access.

## Dependencies
The file depends on Linux IO/list/slab, DRM cache/prime/GEM, TTM BO/resource/mapping APIs, DMA reservation/fence APIs, Radeon TTM helpers, VM invalidation, UVD segment placement, MMIO surface register hooks, PM locks, and tracepoints.

## Integration points
KMS scanout pins framebuffers through this layer. IB pool and other internal allocations use BO creation and pinning indirectly. Command submission validates BO lists here before rings execute. VM invalidation is triggered on moves. MMU notifier/userptr handling calls placement helpers. PRIME import destroy handling is part of BO destruction.

## Risks
Reservation discipline is critical; several functions assert or require held `dma_resv` locks. Cache flag filtering is architecture- and ASIC-specific. Surface register stealing can unmap another BO's CPU mapping. Pin accounting must stay balanced. BO-list validation trades placement preference against per-IB move limits, so changes can affect performance and memory pressure behavior.

## Test/build signals
Signals include successful GEM allocation/free, scanout pinning, command submission with relocations, PRIME import cleanup, userptr invalidation, CPU mmap faults on invisible VRAM, and debug logs for forced delete or pin failures. Build requires TTM, DRM GEM/PRIME, and Radeon TTM symbols.
