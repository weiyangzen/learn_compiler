# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_ioctl.c

## Purpose
Implements virtio-gpu DRM render ioctls for parameter queries, resource creation/info, transfers, waits, capset retrieval, blob resources, and context initialization.

## Important APIs/Data Structures
`virtio_gpu_ioctls` registers 11 ioctl handlers under `DRM_VIRTIO_NUM_IOCTLS` value 12. `virtio_gpu_create_context()` lazily creates per-file host contexts. `verify_blob()` validates blob memory/flag combinations and fills object parameters.

## Control Flow
Handlers validate UAPI fields and feature availability, create contexts when needed, translate user handles into object arrays, lock reservations for 3D transfers, allocate fences, queue virtio commands, notify the device, and copy results back to userspace. Context init parses capset, ring count, poll mask, and debug name parameters before issuing context create.

## Dependencies
Uses Linux file/sync/uaccess helpers, DRM file APIs, virtgpu UAPI structs/constants, syncobjs through submit code, and shared virtio-gpu command/object/fence APIs.

## Integration Points
The DRM driver installs this ioctl table. Ioctls coordinate with `virtgpu_object.c`, `virtgpu_gem.c`, `virtgpu_submit.c`, fence handling, capset cache handling, and host command queue code.

## Risks
User pointer copying, blob flag validation, context ring masks, and object lifetime after handle creation are security-sensitive. Some paths require virgl or blob features and must reject unsupported combinations consistently.

## Test/Build Signals
Tests should cover all ioctls, invalid flags, missing features, capset caching timeouts, blob variants, transfer validation, waits, and context init duplicate/error cases.
