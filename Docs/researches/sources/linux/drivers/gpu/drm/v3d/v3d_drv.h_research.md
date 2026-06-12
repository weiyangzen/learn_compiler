# Research: sources/linux/drivers/gpu/drm/v3d/v3d_drv.h

## Purpose
Central V3D driver header defining device state, queue state, job structures, BO/fence/perfmon structures, register access macros, utility helpers, and cross-file prototypes.

## Important APIs and Data Structures
Defines `v3d_stats`, `v3d_queue_state`, `v3d_perfmon`, generation and IRQ enums, `v3d_dev`, `v3d_file_priv`, `v3d_bo`, `v3d_fence`, generic and specialized job structures, CPU job/query structures, submit extension structures, wait helpers, register access macros, and prototypes for BO, debugfs, GEM, IRQ, MMU, perfmon, scheduler, sysfs, and submit functions.

## Control Flow
The header provides inline conversions, queue-name formatting, timeout conversion, wait macros, and stats refcount helpers used throughout the driver. Runtime flow is implemented by the C files that include it.

## Dependencies
Depends on Linux delay, mutex, spinlock, workqueue, DRM encoder/GEM/shmem, DRM scheduler, V3D performance-counter definitions, and V3D UAPI.

## Integration Points
Included by all V3D C files in this subset. It is the contract tying `v3d_drv.c`, `v3d_bo.c`, `v3d_gem.c`, `v3d_irq.c`, `v3d_mmu.c`, `v3d_perfmon.c`, and debugfs together.

## Risks
Structure or enum changes can break IOCTL, scheduler, and interrupt assumptions. Register macros assume mapped base pointers are valid for the active generation.

## Test and Build Signals
A full V3D build validates prototypes and shared structures. Runtime signals include coherent queue stats, job lifecycle, BO management, and generation-specific register access.
