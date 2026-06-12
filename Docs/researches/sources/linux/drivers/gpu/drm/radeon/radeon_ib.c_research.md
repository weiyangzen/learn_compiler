# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ib.c

## Purpose
This file manages Radeon indirect buffers (IBs), the suballocated command memory used to submit GPU command streams through rings. It allocates/free IB storage, schedules IBs with synchronization and fences, initializes the IB pool, tests rings, and exposes debugfs information for the suballocator.

## Important APIs/data structures
- `radeon_ib_get()` allocates a suballocated block, initializes `struct radeon_ib`, and computes CPU/GPU addresses.
- `radeon_ib_free()` releases sync state, suballocation, and fence reference.
- `radeon_ib_schedule()` submits an IB, optional SI constant IB, VM flushes, inter-ring syncs, and emits the completion fence.
- `radeon_ib_pool_init()` and `radeon_ib_pool_fini()` manage `rdev->ring_tmp_bo`.
- `radeon_ib_ring_tests()` runs ASIC ring tests and disables failed non-primary rings.
- `radeon_debugfs_sa_init()` creates `radeon_sa_info` when debugfs is enabled.

## Control flow
Allocation pulls memory from `rdev->ring_tmp_bo`; VM-backed IBs use `RADEON_VA_IB_OFFSET` plus suballocation offset, while non-VM IBs use the real GPU address. Scheduling rejects empty IBs and non-ready rings, reserves ring space, grabs a VM id when needed, syncs against fences from other rings, flushes VM state, emits optional constant IB before the main IB, emits a fence, attaches that fence to VM and constant IB state, then commits the ring with the requested HDP flush. Pool initialization creates and starts the suballocator in GTT, choosing write-combined flags only for Bonaire and newer.

## Dependencies
The file depends on the Radeon ring, fence, VM, sync, and suballocator APIs declared elsewhere in the driver, plus DRM debugfs and `drm_suballoc` primitives through the object layer. It consumes `RADEON_NUM_RINGS`, ring indices, `RADEON_IB_POOL_SIZE`, and GTT domain/flag constants.

## Integration points
Command submission and ring tests rely on these APIs to turn validated command buffers into GPU-visible IBs. The KMS open path maps the IB pool into per-file VMs for Cayman and newer. The object layer provides the backing suballocator, and the fence layer signals completion for later BO reservation and SA reuse.

## Risks
Fence and sync lifetime must stay paired with suballoc lifetime; leaking or freeing too early would corrupt command submission. VM IB addressing assumes the IB pool is mapped at `RADEON_VA_IB_OFFSET`. Ring lock undo paths must be maintained on every scheduling error. Ring tests deliberately disable failed non-GFX rings but fail the device acceleration path when the GFX ring fails.

## Test/build signals
Useful signals include successful `radeon_ib_pool_init()`, `radeon_ib_ring_tests()` during device bring-up, absence of "failed to get a new IB" and "failed to sync rings" logs, and debugfs `radeon_sa_info` showing sane suballocator state when `CONFIG_DEBUG_FS` is enabled.
