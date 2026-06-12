# Research: sources/linux/drivers/accel/rocket/rocket_drv.h

## Purpose
Declares Rocket-private per-file and per-domain state shared between the top-level driver, GEM layer, and job scheduler.

## Important APIs/Data Structures
`struct rocket_iommu_domain` wraps an `iommu_domain` with a `kref`. `struct rocket_file_priv` carries the owning `rocket_device`, the per-file IOMMU domain, a `drm_mm` address allocator plus lock, and the per-file `drm_sched_entity`. It also declares `rocket_iommu_domain_get()` and `rocket_iommu_domain_put()`.

## Control Flow
No direct runtime logic is defined here, but open/close, BO mapping, and job submission all depend on these struct fields being initialized and reference-counted correctly.

## Dependencies
Includes DRM MM and scheduler headers plus `rocket_device.h`.

## Integration Points
Used by `rocket_drv.c` to allocate file-private state, by `rocket_gem.c` to allocate and free IOMMU address space for BOs, and by `rocket_job.c` to bind jobs to the per-file scheduler entity and IOMMU domain.

## Risks
The per-file domain model means every BO and job must hold references carefully; otherwise BO destruction or job completion can free a domain still in use by the other subsystem.

## Test/Build Signals
Compile-time consistency across the Rocket source set is the main signal. Runtime validation appears through successful open/close, BO lifetime, and job scheduling.
