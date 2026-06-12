# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_vq.c

## Purpose
Implements virtio-gpu control and cursor virtqueue command plumbing. It allocates command buffers, queues scatter-gather lists to virtqueues, handles host responses, emits fences, wakes wait queues, and exposes helpers for 2D resources, 3D contexts, display/capset/EDID queries, blob resources, UUID assignment, host-visible mapping, scanout, cursor updates, and drm_panic paths.

## Important APIs/Data Structures
Key public helpers include `virtio_gpu_alloc_vbufs`, `virtio_gpu_dequeue_ctrl_func`, `virtio_gpu_notify`, resource create/flush/transfer helpers, context helpers, `virtio_gpu_cmd_get_display_info`, `virtio_gpu_cmd_get_capset`, `virtio_gpu_cmd_get_edids`, `virtio_gpu_cmd_map`, `virtio_gpu_cmd_unmap`, `virtio_gpu_cmd_resource_create_blob`, and `virtio_gpu_cmd_set_scanout_blob`. The central object is `struct virtio_gpu_vbuffer`, which carries inline command/response storage, optional out data, response callback, object array, and sequence number. Virtio GPU protocol structs are filled with little-endian fields.

## Control Flow
Virtqueue callbacks schedule dequeue work. Dequeue workers disable callbacks, reclaim completed vbuffers, inspect response headers, process fence events, run response callbacks, wake queue waiters, release object arrays, and free vbuffers. Normal queueing enters the DRM device, waits for virtqueue space under queue locks, optionally emits fences and attaches them to reservation objects, adds SGs, records a sequence, and defers host notification until `virtio_gpu_notify`. Cursor queueing has its own queue and kicks immediately. Query commands allocate larger response buffers and update device state in callbacks.

## Dependencies
Depends on virtio core, virtqueue SG APIs, DMA mapping, DRM EDID/hotplug helpers, virtio GPU protocol definitions from `virtgpu_drv.h`, tracepoints, fence processing, object arrays, wait queues, spinlocks, and DMA sync behavior for shmem objects.

## Integration Points
This file is the command backend used by object creation/destruction, display probing, capset caching, cursor programming, blob/VRAM mapping, scanout setup, and panic display update paths. Response callbacks synchronize with `resp_wq`, update cached output/capability/EDID state, and signal DRM hotplug or write resource UUID/map state.

## Risks
Queue-space waiting must not deadlock with callbacks or device removal. Vbuffer ownership is delicate because callbacks, object arrays, response buffers, and data buffers are all released from completion paths. Panic helpers use atomic allocation and skip the normal locking/waiting profile, so callers must tolerate failures. Unsupported or erroneous host responses can leave states as error and wake waiters. DMA synchronization only applies to shmem objects when the virtio DMA quirk is absent.

## Test/Build Signals
No local build was run for this report. Build coverage comes from the virtio-gpu driver object that includes this file. Runtime signals include tracepoints, DRM error/debug logs, fence events, wait queue wakeups, and hotplug events after display/EDID responses.
