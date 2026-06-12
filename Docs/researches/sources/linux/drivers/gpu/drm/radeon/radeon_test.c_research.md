# Research: sources/linux/drivers/gpu/drm/radeon/radeon_test.c

## Purpose
- Provides self-test helpers for Radeon BO move/copy paths and inter-ring semaphore synchronization.
- Exercises GTT-to-VRAM and VRAM-to-GTT copies across the GTT aperture using DMA or blit engines.
- Exercises two-ring and three-ring semaphore ordering, including UVD/VCE dummy message paths needed for media rings.

## Important APIs/Data Structures
- `radeon_test_moves()` invokes `radeon_do_test_moves()` for DMA and blit copy paths when supported.
- `radeon_test_create_and_emit_fence()` emits a fence directly or via UVD/VCE create/destroy messages for media rings.
- `radeon_test_ring_sync()` checks two-ring semaphore wait/signal ordering.
- `radeon_test_ring_sync2()` checks that one semaphore signal releases exactly one of two waiting rings first, then a second signal releases the other.
- `radeon_test_syncing()` walks ready ring combinations and invokes the sync tests.

## Control Flow
- BO move testing allocates one pinned VRAM BO and many 1 MiB GTT BOs, writes pointer patterns into GTT, copies to VRAM, validates, rewrites VRAM, copies back, and validates GTT.
- Copy submission selects DMA or blit ring index, waits on the returned fence, and cleans up pinned BOs and fences on every failure label.
- Two-ring sync creates one semaphore, queues waits and fences on ring A, verifies they do not signal before ring B signals, and repeats for a second wait.
- Three-ring sync queues waits on rings A and B, signals once from ring C, polls to ensure exactly one fence signaled, signals again, then waits for both fences.
- Sync enumeration skips unavailable rings and a known unsupported VCE2-to-VCE1 direction.

## Dependencies
- Depends on Radeon BO creation, reserve, pin, kmap, copy, fence, ring, semaphore, UVD, and VCE helpers.
- Depends on DRM logging macros and Radeon ring index constants.
- Uses `radeon_reg.h` and `radeon.h` for register and driver structures.

## Integration Points
- Typically invoked from driver test or bring-up paths to validate memory movement and ring synchronization after initialization.
- Media ring support integrates with `radeon_uvd_get_create_msg()`, `radeon_uvd_get_destroy_msg()`, `radeon_vce_get_create_msg()`, and `radeon_vce_get_destroy_msg()`.
- Test failures surface through DRM_ERROR and final `pr_warn()` messages, not through a standalone test framework.

## Risks
- The move test scales with GTT size and can allocate many 1 MiB BOs, making it expensive on large apertures.
- Pointer-pattern validation uses CPU mappings around GPU copies; cache coherency and mapping failures can make failures noisy.
- Synchronization tests intentionally sleep and poll, so they are unsuitable for atomic or latency-sensitive contexts.
- Media-ring fence testing depends on dummy create/destroy messages being accepted by firmware.
- Error unwinding is label-heavy and must preserve BO reserve/unreserve and fence references.

## Test/Build Signals
- Build checks availability of copy, UVD, VCE, fence, and semaphore APIs.
- Runtime success is logged by per-offset copy test messages, "Fence X was first signaled", and absence of "Error while testing" warnings.
