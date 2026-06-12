# Research: sources/linux/drivers/vdpa/vdpa_user/iova_domain.h

## Purpose
This header declares the VDUSE IOVA-domain data structures and APIs used to provide software IOTLB and bounce-buffer services.

## Important APIs/Data Structures
Constants define the starting IOVA PFN and 4 KiB bounce-map granularity. `struct vduse_bounce_map` stores kernel bounce page, optional user bounce page, and original physical address. `struct vduse_iova_domain` stores streaming/coherent IOVA domains, bounce maps, bounce size, IOVA limit, IOTLB, locks, anonymous file, and user-bounce state. Function declarations cover map management, sync, streaming map/unmap, coherent allocation/free, bounce reset, user bounce pages, create/destroy, and module-level init/exit.

## Control Flow
The header itself has no runtime flow. Callers create a domain, perform mapping/sync operations while a VDUSE device runs, optionally install user bounce pages, and destroy the domain to release backing resources.

## Dependencies
It includes IOVA, DMA mapping, and vhost IOTLB headers. Implementations require page, file, mmap, and anonymous inode infrastructure.

## Integration Points
This is the boundary between VDUSE device code and the IOVA-domain implementation in `iova_domain.c`. It lets the device layer treat DMA mapping through a small API rather than directly manipulating bounce maps and IOTLB entries.

## Risks
The public struct exposes internal fields, so callers could theoretically depend on implementation details. DMA direction, IOVA limit, bounce size alignment, and user-bounce lifetime must match assumptions in `iova_domain.c`.

## Test/Build Signals
Compile success verifies declarations match `iova_domain.c`. Runtime signals are correct VDUSE DMA behavior, valid mmap access to mapped pages, and clean domain teardown.
