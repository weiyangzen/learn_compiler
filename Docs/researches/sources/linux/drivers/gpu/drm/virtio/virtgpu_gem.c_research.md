# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_gem.c

## Purpose
Implements GEM handle creation, dumb-buffer creation, GEM open/close context attachment, and `virtio_gpu_object_array` reservation/reference helpers.

## Important APIs/Data Structures
`virtio_gpu_gem_create()` wraps object creation plus GEM handle creation. `virtio_gpu_mode_dumb_create()` creates 32-bpp scanout buffers. `struct virtio_gpu_object_array` batches GEM objects for reservation locking, fence attachment, command references, and delayed freeing.

## Control Flow
Dumb create validates 32 bpp, computes pitch/size, selects classic or guest blob resource parameters, creates the object, and returns handle/pitch. GEM open creates/attaches resources to a per-file 3D context when virgl is active. Object arrays are allocated from handles, lock reservations, reserve fences, add fences, and free references immediately or through delayed work.

## Dependencies
Uses DRM file/GEM helpers, DRM fourcc, dma-resv helpers, virtio-gpu object and command APIs, and shared driver state.

## Integration Points
Called by DRM dumb-create hook, GEM object funcs in `virtgpu_object.c`, submit paths, KMS plane updates, and command queue APIs that carry object arrays.

## Risks
Error handling around handle creation must drop the correct reference. Reservation locking differs for one versus multiple objects. Dumb blob selection depends on resource blob support without virgl.

## Test/Build Signals
Runtime tests include dumb buffer creation, GEM open/close with virgl contexts, multi-object execbuffer reservation, and fence propagation to reservations.
