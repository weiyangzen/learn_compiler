# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.c

## Purpose
This file implements AMDGPU synchronization objects used to collect DMA fences that a submission must wait on. It keeps the latest fence per fence context, filters reservation-object fences by owner and sync mode, extracts KFD fences, moves/clones sync objects, pushes dependencies to DRM scheduler jobs, waits, and frees entries.

## Important APIs/Data Structures
The main exported APIs are `amdgpu_sync_create`, `amdgpu_sync_fence`, `amdgpu_sync_resv`, `amdgpu_sync_kfd`, `amdgpu_sync_peek_fence`, `amdgpu_sync_get_fence`, `amdgpu_sync_clone`, `amdgpu_sync_move`, `amdgpu_sync_push_to_job`, `amdgpu_sync_wait`, `amdgpu_sync_free`, `amdgpu_sync_init`, and `amdgpu_sync_fini`. Local `struct amdgpu_sync_entry` stores one hlist node and fence pointer. Entries are allocated from `amdgpu_sync_slab`.

## Control Flow
Creation initializes the hash table. Adding a fence first tries to find an entry for the same context or a signaled entry to replace; it retains only the later fence. Reservation sync iterates READ-usage fences, unwraps fence chains, tests owner/mode rules, then adds the chain fence once a relevant contained fence is found. KFD sync scans bookkeeping fences and adds only KFD-owned ones. Peek removes signaled entries and, for same-ring scheduler fences, can return the scheduled fence instead of finished fence. Get removes and returns the next unsignaled fence. Clone copies unsignaled fences; move transfers hash buckets; push adds dependencies to a job; wait blocks on each fence and frees entries.

## Dependencies
The file depends on Linux DMA fence chain APIs, hashtables, slab caches, DRM scheduler fences, AMDGPU ring/job/device structures, KFD fence identification, reservation objects, and debug eviction flags.

## Integration Points
Command submission, VM updates, KFD interactions, reservation-object synchronization, and DRM scheduler dependency setup all use this sync object. Owner constants from `amdgpu_ring.h` drive filtering of VM, KFD, and undefined fences.

## Risks
Correctness depends on fence owner classification. The hash has only 16 buckets, so many contexts can increase scan cost. `amdgpu_sync_resv` adds the chain fence `f` after testing contained `tmp`, which relies on DMA fence chain semantics. Callers must initialize/finalize the slab subsystem around sync object use.

## Test/Build Signals
Runtime signals include dependency counts on scheduled jobs, skipped same-owner fences under NE/EQ modes, KFD fence filtering, cleanup of signaled fences, and successful waits. Build signals include DMA fence chain and DRM scheduler APIs matching the implementation.
