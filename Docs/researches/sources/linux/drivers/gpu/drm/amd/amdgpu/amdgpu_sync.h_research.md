# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sync.h

## Purpose
This header declares the AMDGPU sync object used to store DMA fences needed before command submission or memory operations can proceed.

## Important APIs/Data Structures
`enum amdgpu_sync_mode` defines fence filtering modes: always sync, sync to non-equal owner, sync to equal owner, and explicit-only. `struct amdgpu_sync` contains a small Linux hashtable of fence entries. Public prototypes cover creation, fence/reservation/KFD ingestion, peeking/getting fences, cloning/moving, pushing dependencies to a job, waiting, freeing, and subsystem init/fini.

## Control Flow
The header has declarations only. Runtime behavior is implemented in `amdgpu_sync.c`, where the hash table stores one relevant latest fence per context and filters reservation fences by owner and mode.

## Dependencies
It includes Linux hashtable support and forward-declares DMA fence, reservation, AMDGPU device, ring, and job types. Callers need the full definitions when they manipulate those objects outside this header.

## Integration Points
AMDGPU CS, VM, memory reservation, and scheduler job code use this interface to gather and transfer dependencies. KFD-aware paths call `amdgpu_sync_kfd` for eviction/bookkeeping fences.

## Risks
The compact hash table is simple but not self-synchronized; callers must provide any required external locking. Mode semantics depend on consistent owner values across scheduler and KFD fences. Forgetting `amdgpu_sync_free` leaks fence references until object teardown.

## Test/Build Signals
Build signals include all callers compiling against the enum and prototypes. Runtime signals include correct dependency filtering, job dependency insertion, interruptible wait behavior, and slab lifecycle through `amdgpu_sync_init/fini`.
