# Research: sources/linux/drivers/accel/rocket/rocket_drv.c

## Purpose
Provides the Rocket top-level platform and DRM driver: module registration, one-facade DRM device creation, per-file private state setup, IOMMU-domain lifetime management, core probe/remove, runtime PM hooks, and ioctl table wiring.

## Important APIs/Data Structures
Key pieces are `rocket_iommu_domain_create()/put()`, `rocket_open()`, `rocket_postclose()`, `rocket_probe()`, `rocket_remove()`, the `rocket_drm_driver`, and the `rocket_driver` platform driver. `struct rocket_file_priv` from `rocket_drv.h` is allocated here and attached to each `drm_file`.

## Control Flow
Module init creates a simple platform device named `rknn` for the DRM facade and registers the core-matching platform driver. On first core probe, `rocket_device_init()` creates the facade DRM device; every core probe then fills the next `rdev->cores[]` slot and calls `rocket_core_init()`. File open allocates a private IOMMU paging domain, initializes a DRM MM range over the domain aperture, and initializes a scheduling entity across all active cores. File close destroys that state and drops the module reference. Runtime PM enables/disables clocks around idleness checks.

## Dependencies
Relies on DRM accel/GEM/ioctl infrastructure, platform/OF probing, IOMMU domain APIs, runtime PM, and the Rocket core, GEM, and job modules.

## Integration Points
This is the Rocket subsystem root. It publishes the ioctls implemented by `rocket_gem.c` and `rocket_job.c`, owns the per-file domain and scheduler entity used by both, and connects per-core PM callbacks to the resources initialized in `rocket_core.c`.

## Risks
The facade pattern introduces global state (`drm_dev`, `rdev`) and a split between core devices and the single user-visible DRM device. Probe ordering, core indexing, and `num_cores` updates must stay consistent or userspace can open a device with an incomplete scheduler set. The per-file IOMMU domain is created from `cores[0].dev`, so open before any successful core probe would be invalid, though the facade is only created during core probe.

## Test/Build Signals
Runtime signals include creation of the `rocket` DRM device, successful core probe/remove across multiple cores, functional open/close paths, and clock gating behavior through runtime PM. The module metadata identifies the driver as the DRM driver for Rockchip NPU IP.
