# Research: sources/linux/drivers/gpu/drm/panfrost/Kconfig

## Purpose
This file defines the kernel configuration symbol `DRM_PANFROST`, enabling the Panfrost DRM driver for ARM Mali Midgard and Bifrost GPUs. It declares architecture and subsystem requirements and selects helper subsystems needed by the driver.

## Important APIs/Data Structures
The important entity is the `config DRM_PANFROST` tristate. It is not C code, but its dependency and select clauses control whether the Panfrost object files can be built. It depends on DRM, ARM or ARM64 or compile-test, non-`GENERIC_ATOMIC64`, and MMU support. It selects DRM scheduler, IOMMU support, ARM LPAE I/O page tables, GEM shmem helpers, devfreq, simple-on-demand governor, and device core dump support.

## Control Flow
During Kconfig resolution, `DRM_PANFROST` is offered when its dependencies are satisfied. If selected as built-in or module, the selected helper options are enabled as needed, and the Makefile can include `panfrost.o` through `obj-$(CONFIG_DRM_PANFROST)`.

## Dependencies
The dependency list reflects driver implementation requirements: DRM render/GEM APIs, MMU and IOMMU page-table code, target ARM-family GPU integration, scheduler infrastructure, shmem-backed GEM objects, devfreq/OPP scaling, and devcoredump for job-failure dumps.

## Integration Points
This file integrates the Panfrost driver into the kernel configuration system. It coordinates with `sources/linux/drivers/gpu/drm/panfrost/Makefile`, which consumes `CONFIG_DRM_PANFROST`, and with source files that call DRM scheduler, IOMMU LPAE, GEM shmem, devfreq, and devcoredump APIs.

## Risks
The `!GENERIC_ATOMIC64` dependency is tied to `IOMMU_IO_PGTABLE_LPAE`; relaxing it without fixing the page-table dependency could produce unsupported builds. The driver selects `DEVFREQ_GOV_SIMPLE_ONDEMAND`, matching runtime assumptions in `panfrost_devfreq.c`. Missing or stale select clauses can cause build failures when source code starts using new helpers.

## Test/Build Signals
Useful signals are Kconfig visibility on supported architectures, `m` and `y` builds of `CONFIG_DRM_PANFROST`, and successful dependency resolution for DRM scheduler, IOMMU LPAE, shmem GEM, devfreq, and devcoredump. Compile-test coverage should verify the symbol builds outside native ARM targets when dependencies permit.
