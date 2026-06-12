# Research: sources/linux/drivers/gpu/drm/lima/lima_l2_cache.h

## Purpose
This header declares lifecycle and flush helpers for Mali L2 cache IP blocks used by Lima scheduler pipes.

## Important APIs/Data Structures
It forward-declares `struct lima_ip` and declares `lima_l2_cache_resume`, `lima_l2_cache_suspend`, `lima_l2_cache_init`, `lima_l2_cache_fini`, and `lima_l2_cache_flush`.

## Control Flow
The implementation initializes cache registers, maintains a lock in `lima_ip.data`, flushes cache state, and participates in device suspend/resume.

## Dependencies
It depends on Lima IP objects and register definitions in the C implementation.

## Integration Points
`lima_device.c` initializes one or more L2 cache IPs and associates them with GP/PP scheduler pipes.

## Risks
Flush ordering matters around MMU switches and task execution. Multi-cache Mali-450 configurations require pipe mapping to the correct L2 cache groups.

## Test/Build Signals
Build validates prototypes. Runtime signals include successful IP init, task execution without stale cache artifacts, and timeout-free cache flushes.
