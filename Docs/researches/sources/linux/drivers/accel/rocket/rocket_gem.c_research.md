# Research: sources/linux/drivers/accel/rocket/rocket_gem.c

## Purpose
Implements Rocket GEM buffer objects on top of shmem, including userspace BO creation, IOMMU mapping into the per-file domain, and cache/domain sync ioctls before and after accelerator execution.

## Important APIs/Data Structures
`struct rocket_gem_object` extends `drm_gem_shmem_object` with the owning `rocket_file_priv`, referenced IOMMU domain, allocated `drm_mm_node`, mapped size, and returned DMA address. Public entry points are `rocket_gem_create_object()`, `rocket_ioctl_create_bo()`, `rocket_ioctl_prep_bo()`, and `rocket_ioctl_fini_bo()`.

## Control Flow
Create-BO allocates shmem-backed pages, stores per-file/domain ownership, creates a GEM handle, reserves an IOVA range from the file-private `drm_mm`, and maps the SG table into the file’s IOMMU domain. Prep-BO waits on write fences, then syncs the SG table for CPU access. Fini-BO syncs the same table back for device access. Object free unmaps the IOVA, removes the MM node, drops the domain ref, and frees the shmem GEM object.

## Dependencies
Uses DRM shmem GEM helpers, DMA-buf reservation waits, IOMMU map/unmap helpers, DMA sync helpers, and the per-file state from `rocket_drv.h`.

## Integration Points
The DMA address returned here is consumed by userspace job descriptors submitted through `rocket_job.c`. Fence waits in prep/fini integrate with the implicit reservation fences attached during job submission.

## Risks
The BO lifetime spans GEM, `drm_mm`, and IOMMU state. If handle creation succeeds but later mapping fails, the unwind path must not double-remove the MM node or free the domain too early. The code assumes `iommu_map_sgtable()` may enlarge the mapped size and updates the stored size accordingly.

## Test/Build Signals
Exercised by the `ROCKET_CREATE_BO`, `ROCKET_PREP_BO`, and `ROCKET_FINI_BO` ioctls. Observable signals are valid returned handles/IOVAs, prep timeouts on busy reservations, and correct cleanup when GEM objects are dropped.
