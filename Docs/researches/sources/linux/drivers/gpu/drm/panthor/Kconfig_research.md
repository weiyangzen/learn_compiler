# Research: sources/linux/drivers/gpu/drm/panthor/Kconfig

## Purpose
Adds the `DRM_PANTHOR` kernel configuration option for the Panthor DRM driver, covering ARM Mali/Immortalis CSF-based Valhall GPUs.

## Important APIs and Data Structures
Defines a tristate symbol `DRM_PANTHOR`. Its dependency set requires DRM, ARM or ARM64 or compile-test, non-`GENERIC_ATOMIC64` for LPAE IOMMU support, and MMU support. It selects devfreq simple-ondemand, DRM execution helpers, GEM shmem, GPUVM, DRM scheduler, IOMMU LPAE support, generic IOMMU support, and PM devfreq.

## Control Flow
Kconfig resolution controls whether `drivers/gpu/drm/panthor/Makefile` builds the `panthor` module or builtin object. The help text clarifies that CSF-based Valhall G-series GPUs use Panthor, while non-CSF G68/G78 stay with Panfrost.

## Dependencies
Depends on kernel DRM, IOMMU, MMU, devfreq, and architecture support. The selected symbols reflect compile-time dependencies visible in Panthor source files: DRM scheduler, GPUVM, shmem GEM, LPAE io-pgtable, and OPP/devfreq.

## Integration Points
Integrated into the DRM Kconfig tree. Enabling this symbol causes the Panthor object list in the sibling Makefile to be included and exposes the platform driver defined in `panthor_drv.c`.

## Risks
The `!GENERIC_ATOMIC64` dependency is important because the driver selects `IOMMU_IO_PGTABLE_LPAE`; relaxing it can break builds or runtime on unsupported 32-bit atomic configurations. Missing selected helpers would surface as unresolved symbols in Panthor modules.

## Test and Build Signals
Expected build signal is successful `CONFIG_DRM_PANTHOR=m` or builtin compile on ARM/ARM64 or compile-test targets. Runtime signal is platform binding for compatible strings such as `arm,mali-valhall-csf`, `rockchip,rk3588-mali`, or `mediatek,mt8196-mali`.
