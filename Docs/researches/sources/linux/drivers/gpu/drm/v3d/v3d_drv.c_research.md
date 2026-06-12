# Research: sources/linux/drivers/gpu/drm/v3d/v3d_drv.c

## Purpose
Implements the V3D platform DRM driver: parameter IOCTLs, file lifecycle, fdinfo statistics, platform probe/remove, hardware resource mapping, DRM registration, and module metadata.

## Important APIs and Data Structures
Defines module parameter `super_pages`, `v3d_get_param_ioctl()`, `v3d_open()`, `v3d_postclose()`, `v3d_get_stats()`, fdinfo printing, DRM file operations, IOCTL table, DRM driver descriptor, OF match table, platform probe/remove, and SMS power helpers.

## Control Flow
Probe allocates the V3D DRM device, maps hub/core/bridge/GCA/SMS registers as available, obtains clocks/resets, identifies hardware generation, initializes locks and perfmon, configures DMA, initializes GEM/MMU/scheduler state, registers IRQs, initializes sysfs, registers DRM, and enables runtime components. Remove unregisters DRM, disables IRQs, destroys sysfs/GEM, powers down SMS, and releases resources. Open allocates per-file stats/perfmon state; postclose releases it.

## Dependencies
Depends on Linux platform, OF, clocks, resets, DMA mapping, MMIO, DRM core/managed APIs, V3D UAPI, and local V3D subsystems declared in `v3d_drv.h`.

## Integration Points
Connects BO, GEM, IRQ, MMU, perfmon, debugfs, sysfs, scheduler, and submit paths. OF match data binds Broadcom V3D-compatible devices.

## Risks
Probe ordering is complex and generation-dependent. Resource mapping names differ across hardware variants. Statistics lifetime spans file and queue state. Error unwinds must mirror initialization.

## Test and Build Signals
Signals include platform probe on matching OF nodes, successful IOCTL parameter queries, fdinfo output, clean open/close, registered DRM device, and remove without leaks or IRQ use-after-free.
