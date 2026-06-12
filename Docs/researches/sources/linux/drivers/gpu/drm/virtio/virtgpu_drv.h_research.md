# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_drv.h

## Purpose
Defines the shared virtio-gpu internal data model and function declarations used across driver, KMS, GEM, virtqueue, fence, ioctl, PRIME, plane, and submit files.

## Important APIs/Data Structures
Key structures include `virtio_gpu_object_params`, `virtio_gpu_object`, shmem/VRAM object wrappers, `virtio_gpu_object_array`, fence/event/vbuffer types, `virtio_gpu_output`, framebuffer and plane state wrappers, queues, capset/cache state, `virtio_gpu_device`, and per-file `virtio_gpu_fpriv`.

## Control Flow
The header has no executable flow but defines cross-module contracts. It declares initialization, GEM lifecycle, command submission, scanout, fence, PRIME, debugfs, VRAM, and execbuffer APIs.

## Dependencies
Includes Linux virtio, DMA direction, virtio GPU UAPI, DRM atomic/driver/encoder/framebuffer/GEM/ioctl/probe helpers, shmem GEM helpers, and virtgpu UAPI.

## Integration Points
Every virtio-gpu source in this subset includes this header. It also declares functions implemented by files outside the listed subset, especially virtqueue and VRAM helpers.

## Risks
This header centralizes lifetime-sensitive state: resource ids, host-visible memory, fence contexts, per-file contexts, and queue state. Structure changes ripple broadly and can break ABI-facing ioctl behavior indirectly.

## Test/Build Signals
Build failures here expose interface drift across virtio-gpu objects. Runtime signals include correct feature flags, context creation, resource management, and queue/fence operation.
