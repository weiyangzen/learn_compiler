# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_submit.c

## Purpose
Implements the virtio-gpu execbuffer ioctl submission pipeline, including command copy, BO list handling, in/out syncobjs, fence fd in/out, ring-index fencing, DRM fence events, and cleanup.

## Important APIs/Data Structures
`struct virtio_gpu_submit` holds all transient submission state. `struct virtio_gpu_submit_post_dep` stores syncobj post-dependency state and optional timeline fence chains.

## Control Flow
Execbuffer validates virgl and flags, resolves ring index/fence context, creates context, initializes submission state and optional out fence, copies BO handles and command buffer, parses output syncobjs, waits/resets input syncobjs, waits input fence fd, locks BO reservations, queues `virtio_gpu_cmd_submit()`, installs out fence fd, updates post syncobjs, marks transferred ownership, and runs cleanup.

## Dependencies
Uses dma-fence unwrap, sync files, DRM syncobjs/timelines, DRM file APIs, UAPI execbuffer structs, virtio-gpu GEM array helpers, command submission, and fence allocation.

## Integration Points
Registered as `VIRTGPU_EXECBUFFER` in `virtgpu_ioctl.c`. It uses per-file context/ring state from `virtio_gpu_fpriv` and object array helpers from `virtgpu_gem.c`.

## Risks
User stride/copy validation, syncobj reset semantics, fence context self-wait avoidance, and ownership transfer after command queueing are subtle. Cleanup must not free buffers handed to the virtqueue.

## Test/Build Signals
Tests should cover execbuffer with BO lists, in/out fence fds, binary and timeline syncobjs, ring-index submissions, invalid flags, self-context fences, and error cleanup.
