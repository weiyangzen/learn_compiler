# Research: sources/linux/drivers/gpu/drm/etnaviv/Kconfig

## Purpose
This file defines Kconfig options for building the Etnaviv DRM driver for Vivante GPU IP cores and its optional thermal throttling support.

## Important APIs/Data Structures
The important symbols are `CONFIG_DRM_ETNAVIV` and `CONFIG_DRM_ETNAVIV_THERMAL`. `DRM_ETNAVIV` is a tristate depending on `DRM` and `MMU`, and it selects support libraries such as `SHMEM`, `SYNC_FILE`, `TMPFS`, `WANT_DEV_COREDUMP`, `DRM_SCHED`, and CMA/DMA_CMA when available. `DRM_ETNAVIV_THERMAL` is a boolean defaulting to `y` and gates thermal cooling support.

## Control Flow
There is no runtime control flow. During kernel configuration, selecting `DRM_ETNAVIV` enables the object list in the local Makefile and pulls in the required subsystems. Selecting or defaulting `DRM_ETNAVIV_THERMAL` lets the driver compile thermal throttling integration.

## Dependencies
The driver depends directly on the DRM core and an MMU. It relies on selected subsystems for shmem GEM backing, sync-file/dma-fence integration, devcoredump support, command scheduling, and optional contiguous DMA allocation.

## Integration Points
This configuration is consumed by Kbuild and C preprocessor conditionals in Etnaviv sources, especially thermal code in GPU management paths and `CONFIG_DEBUG_FS`/scheduler-related support through the broader kernel config.

## Risks
Changing selected symbols can cause subtle build or runtime regressions: removing `DRM_SCHED` breaks submit scheduling, removing `SYNC_FILE` affects explicit synchronization, and disabling thermal support can expose SoCs to higher thermal risk as stated in the help text.

## Test/Build Signals
Build signals are successful `CONFIG_DRM_ETNAVIV=m` or `=y` compilation and correct inclusion of `etnaviv.o`. Config tests should verify dependencies prevent enabling the driver without DRM/MMU and that thermal code compiles when `DRM_ETNAVIV_THERMAL=y`.
