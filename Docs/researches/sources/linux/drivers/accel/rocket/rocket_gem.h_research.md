# Research: sources/linux/drivers/accel/rocket/rocket_gem.h

## Purpose
Declares the Rocket GEM BO wrapper and the GEM-related ioctl entry points used by the top-level DRM driver.

## Important APIs/Data Structures
`struct rocket_gem_object` embeds `drm_gem_shmem_object` and adds driver-private ownership, IOMMU mapping metadata, and the returned DMA address offset. It declares `rocket_gem_create_object()`, `rocket_ioctl_create_bo()`, `rocket_ioctl_prep_bo()`, `rocket_ioctl_fini_bo()`, and the `to_rocket_bo()` helper.

## Control Flow
This header provides type and function declarations only.

## Dependencies
Depends on DRM shmem GEM helpers and on `rocket_drv.h` types referenced by the BO struct.

## Integration Points
Included by `rocket_drv.c` and `rocket_job.c`. The BO wrapper is the shared object type used both for userspace-visible BO management and for job dependency/fence attachment.

## Risks
Low-level risk comes from keeping this private BO layout synchronized with `rocket_gem.c` and callers that cast from plain GEM objects.

## Test/Build Signals
Compilation across the Rocket translation units is the main signal. Runtime behavior is visible through successful BO ioctls and fence integration.
