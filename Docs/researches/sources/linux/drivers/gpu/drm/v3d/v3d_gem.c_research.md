# Research: sources/linux/drivers/gpu/drm/v3d/v3d_gem.c

## Purpose
Handles V3D hardware initialization, reset, cache maintenance, MMU table setup during GEM init, scheduler startup, and GEM teardown.

## Important APIs and Data Structures
Key APIs are `v3d_reset_sms()`, `v3d_reset()`, `v3d_invalidate_caches()`, `v3d_clean_caches()`, `v3d_gem_init()`, and `v3d_gem_destroy()`. It manipulates V3D core, hub, GCA, bridge, SMS, GMP, cache, and MMU registers through `v3d_drv.h`/`v3d_regs.h`.

## Control Flow
GEM init allocates queue statistics, initializes scheduler queues and MMU state, programs invariant hardware state, sets the page table, initializes a hugepage mount, and starts scheduling. Reset disables IRQs, safely idles generation-specific blocks, resets SMS and V3D hardware, restores the MMU page table, resets IRQ masks, and stops active perfmon tracking. Cache invalidation flushes from outer to inner caches; cache clean waits for writeback completion before signaling jobs.

## Dependencies
Depends on Linux DMA, IO, platform, reset, signal, user access, DRM managed/print helpers, V3D trace hooks, and register definitions.

## Integration Points
Called by `v3d_drv.c` probe/remove and by scheduler/hang recovery paths. Uses IRQ, MMU, perfmon, and scheduler functions declared in `v3d_drv.h`.

## Risks
Reset and cache flows are highly generation-specific. Timeouts leave hardware in uncertain state. Cache-clean locking must avoid races with invalidate operations.

## Test and Build Signals
Signals include successful GEM init/destroy, scheduler startup, hang reset recovery, no cache-clean timeouts, and preserved MMU state after reset.
