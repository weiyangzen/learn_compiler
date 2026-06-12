# Research: sources/linux/drivers/accel/rocket/Kconfig

## Purpose
Defines the build-time enablement and dependency contract for the Rocket DRM accelerator driver targeting Rockchip NPUs such as RK3588.

## Important APIs/Data Structures
The single symbol is `CONFIG_DRM_ACCEL_ROCKET`. It depends on `DRM_ACCEL`, Rockchip/IOMMU/MMU prerequisites or `COMPILE_TEST`, and selects `DRM_SCHED` plus `DRM_GEM_SHMEM_HELPER`.

## Control Flow
Kconfig has no runtime flow. It determines whether the Rocket objects are built and which supporting subsystems become mandatory or auto-selected.

## Dependencies
Depends on `ARCH_ROCKCHIP && ARM64` or `COMPILE_TEST`, `ROCKCHIP_IOMMU` or `COMPILE_TEST`, and `MMU`. It also documents the userspace ABI as `include/uapi/drm/rocket_accel.h`.

## Integration Points
Feeds the `Makefile` in the same directory and, once enabled, exposes the Rocket DRM driver used by Mesa’s userspace Rocket stack.

## Risks
The main risk is configuration skew: enabling the driver without a functioning IOMMU or MMU would violate assumptions baked into the GEM and job code.

## Test/Build Signals
The direct build signal is the `DRM_ACCEL_ROCKET` menu option and its dependency resolution. `COMPILE_TEST` support makes cross-build coverage practical even off Rockchip hardware.
