# Research: sources/linux/include/uapi/drm/virtgpu_drm.h

## Purpose
This header defines the DRM UAPI for virtio-gpu/virtgpu devices. It covers host resource creation, command submission, guest/host transfers, capability queries, blob resources, context initialization, syncobj arrays, fence fd import/export, and mapping offsets.

## Important APIs/Data Structures
The ioctl set includes `MAP`, `EXECBUFFER`, `GETPARAM`, `RESOURCE_CREATE`, `RESOURCE_INFO`, `TRANSFER_FROM_HOST`, `TRANSFER_TO_HOST`, `WAIT`, `GET_CAPS`, `RESOURCE_CREATE_BLOB`, and `CONTEXT_INIT`. Core structs include `drm_virtgpu_map`, `execbuffer`, `execbuffer_syncobj`, `getparam`, resource create/info records, 3D transfer boxes, wait records, capset queries, blob resource creation records, context set-param records, and context init records. Feature constants expose virgl, virgl2, gfxstream Vulkan, Venus, cross-domain, and DRM capsets.

## Control Flow
Userspace queries device parameters to determine 3D, capset, blob, host-visible, cross-device, and context-init support. It creates resources or blob resources, maps BOs through fake offsets, uploads/downloads content with transfer ioctls, initializes rendering contexts with capset/ring/debug-name parameters, and submits command buffers through `EXECBUFFER`. Execbuffer can import/export fence fds, select a ring, and wait/signal syncobj arrays with timeline points.

## Dependencies
The header includes `drm.h` and depends on DRM GEM handles, virtio-gpu host protocol concepts, syncobj and fence-fd semantics, capset definitions, and fixed-width Linux UAPI types. User pointers are stored as `__u64` for command buffers, BO arrays, syncobj arrays, blob commands, and context params.

## Integration Points
Virtgpu integrates with virtualized graphics stacks such as virglrenderer, gfxstream, Venus, host-visible blob memory, DRM syncobjs, dma-buf/resource sharing, and context/ring polling events. `VIRTGPU_EVENT_FENCE_SIGNALED` is the event path for selected ring polling.

## Risks
The host boundary makes validation important: resource dimensions, transfer boxes, blob memory/flag combinations, command sizes, capset buffer sizes, ring indices, and syncobj strides/counts must be checked. Fence fd in/out behavior mutates `fence_fd` on success. Context parameters are extensible and must reject unsupported or inconsistent combinations.

## Test/Build Signals
Signals include UAPI header compilation, virgl/gfxstream userspace builds, getparam/capset coverage, resource create/info and transfer tests, execbuffer validation with fence fd import/export, syncobj array and timeline tests, blob resource mapping tests, context-init parameter tests, and event delivery for poll-ring masks.
