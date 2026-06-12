# Research: sources/linux/drivers/gpu/drm/lima/lima_gem.h

## Purpose
This header defines Lima GEM buffer object state and the public GEM/submit helper API.

## Important APIs/Data Structures
`struct lima_bo` embeds `drm_gem_shmem_object`, a lock, a list of VM mappings, and `heap_size` for growable heap buffers. Inline helpers convert from `drm_gem_object`, read object size, and get the reservation object. Public functions cover heap allocation, object creation, handle creation, VA/info lookup, submit, wait, and VMA flag setup.

## Control Flow
The header has no implementation flow. GEM objects are created from ioctls, opened into per-file VMs, submitted to scheduler pipes with fences, and waited on through DMA reservation helpers.

## Dependencies
It depends on DRM GEM shmem helpers and Lima VM/submit types.

## Integration Points
`lima_drv.c` exposes GEM ioctls. `lima_gem.c` implements object lifecycle and submit synchronization. GP recovery can grow heap BOs through `lima_heap_alloc`.

## Risks
Heap BOs intentionally reject pin/vmap/mmap paths in the implementation. VM mapping state must be empty before free. Reservation-object use must remain consistent with implicit and explicit synchronization.

## Test/Build Signals
Build validates object callbacks and ioctl handlers. Runtime signals include GEM creation, import/open/close VM mappings, submit with BO dependencies, heap growth, and wait ioctl behavior.
