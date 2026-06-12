# Research: sources/linux/include/drm/drm_syncobj.h

## Purpose
`drm_syncobj.h` declares DRM synchronization objects, which wrap DMA fences and expose handle/FD based synchronization primitives to DRM files and userspace.

## Important APIs/Data Structures
`struct drm_syncobj` stores a `kref`, RCU-protected fence pointer, callback list, eventfd list, spinlock, and optional backing file. Inline helpers get/put syncobj references and safely get the current fence under RCU. APIs include find by handle, add timeline point with `dma_fence_chain`, replace fence, find fence by handle/point/flags, create, export handle, and export FD.

## Control Flow
Userspace obtains handles or FDs to syncobjs. Kernel code finds a syncobj from a DRM file, reads or replaces its fence, optionally adds timeline points, and notifies callbacks/eventfds when fences are replaced or signaled. Reference lifetime is managed by `drm_syncobj_get()` and `drm_syncobj_put()`.

## Dependencies
The header depends on `dma-fence`, `dma-fence-chain`, krefs, RCU, spinlocks, lists, file objects, and DRM file-private state.

## Integration Points
Syncobjs are consumed by scheduler dependency helpers, explicit synchronization IOCTLs, eventfd notification paths, and timeline synchronization flows.

## Risks
Direct access to the `fence` field is prohibited; callers must use safe helpers because the pointer is RCU-protected and replaced under lock. Timeline points must be chained correctly. Callback and eventfd lists require careful lock ordering with fence signaling.

## Test/Build Signals
Tests should cover create/destroy refcounts, handle lookup, FD export, fence replace and get, timeline point lookup, callback notification, eventfd notification, and races between replacement and RCU readers.
