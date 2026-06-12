# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_object.c

## Purpose
Implements virtio-gpu GEM object allocation, resource id management, shmem object initialization, host resource creation/attachment, detach with fences, and object cleanup.

## Important APIs/Data Structures
`virtio_gpu_resource_id_get()` allocates host resource ids, optionally using a monotonic workaround. `virtio_gpu_shmem_funcs` defines object callbacks. `virtio_gpu_object_create()` creates shmem GEM resources and issues virtio resource creation commands.

## Control Flow
Object create rounds size, allocates shmem GEM, gets a resource id, initializes scatter-gather memory entries, optionally locks reservations for fenced creation, and creates blob, virgl 3D, or 2D resources before attaching memory. Free either sends `UNREF_RESOURCE` and defers cleanup to completion or immediately frees local resources. Detach fenced sends detach and waits.

## Dependencies
Uses DMA mapping, module params, DRM shmem GEM helpers, reg/print helpers, virtio DMA quirk handling, and shared command/fence APIs.

## Integration Points
Used by GEM creation, dumb buffers, blob resources, PRIME import/export, KMS scanout, and ioctl resource creation. Calls to command queue helpers are implemented outside this subset.

## Risks
Resource id reuse workaround is enabled by default for older virglrenderer behavior. SG entry generation differs when virtio DMA quirks are active. Cleanup depends on host command completion when `bo->created` is true.

## Test/Build Signals
Tests should create/free classic, virgl, guest blob, and imported objects; verify resource id handling; and exercise detach/wait cleanup. Build depends on shmem GEM and virtio command declarations.
