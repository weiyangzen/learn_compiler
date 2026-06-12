# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_fence.c

## Purpose
Implements virtio-gpu dma-fence allocation, emission into virtio command headers, and processing of fence completion events returned by the host.

## Important APIs/Data Structures
`struct virtio_gpu_fence` wraps `struct dma_fence`, ring index, fence id, optional DRM event, and list node. `struct virtio_gpu_fence_driver` stores current/last ids, context, fence list, and lock. `virtio_gpu_fence_ops` names the driver and timeline.

## Control Flow
Allocation partially initializes a fence with seqno 0 until command emission. `virtio_gpu_fence_emit()` assigns the next fence id, adds the fence to the pending list, sets virtio command fence flags/id, and optionally ring index info. `virtio_gpu_fence_event_process()` finds the completed fence, signals matching-context older fences and the target fence, sends DRM events, removes list nodes, and drops references.

## Dependencies
Uses dma-fence core, dma-fence trace events, spinlocks, virtio GPU command headers, and shared driver structs.

## Integration Points
Used by object creation, transfers, plane flushes, submit ioctls, imported object detach, and host completion handling from virtqueue code.

## Risks
Fences must not escape before `virtio_gpu_fence_emit()` assigns seqno. Completion processing only signals fences in the same dma-fence context when walking earlier fences. Event ownership is transferred through `fence->e`.

## Test/Build Signals
Tests should submit fenced commands, verify fence fd/syncobj/event signaling, and inspect debugfs last/current fence ids. Build requires trace and dma-fence support.
