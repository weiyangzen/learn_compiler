# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_g2d.c

## Purpose
This file implements the Exynos G2D 2D acceleration engine exposed through Exynos DRM ioctls. It manages userspace command lists, GEM/userptr buffer mapping, DMA command-list pools, runqueue scheduling, event delivery, IRQ completion, runtime PM, and component registration.

## Important APIs/data structures
- `struct g2d_data` is the device state: MMIO, clock, IRQ, workqueue, DRM device, flags, DMA command-list pool, free/in-use lists, runqueue state, slab cache, and memory pool accounting.
- `struct g2d_cmdlist_node` owns one hardware command list plus buffer metadata and optional event.
- `struct g2d_runqueue_node` groups command lists submitted by one exec ioctl and tracks completion or async cleanup.
- `struct g2d_cmdlist_userptr` tracks pinned user pages and SG mappings for userptr buffers.
- Ioctls: `exynos_g2d_get_ver_ioctl()`, `exynos_g2d_set_cmdlist_ioctl()`, and `exynos_g2d_exec_ioctl()`.
- Per-file hooks `g2d_open()` and `g2d_close()` initialize and clean G2D file-private lists.

## Control flow
Probe allocates device state, creates a single-thread workqueue and runqueue slab, initializes lists and mutexes, gets the clock, enables runtime PM, maps registers, requests IRQ, and adds a component. Bind allocates the DMA command-list pool, registers DMA/IOMMU, and stores `priv->g2d_dev`. Userspace first builds command lists with `SET_CMDLIST`; the code copies commands, validates register offsets, records buffer descriptors, maps GEM or userptr addresses, appends a bitblt start, and moves nodes to the file in-use list. `EXEC` splices file lists into a runqueue node, queues worker execution, and optionally waits. The worker starts DMA when the engine is idle. IRQs send per-command events on GCF completion and finish the runqueue on ACF completion.

## Dependencies
The file depends on DRM Exynos UAPI structs, GEM helpers, DMA mapping, page pinning/scatter-gather APIs, workqueues, completions, runtime PM, clocks, IRQs, and the component framework. It uses the shared Exynos DMA device selected by the master driver.

## Integration points
The main DRM driver invokes G2D open/close and exposes G2D ioctls. `struct drm_exynos_file_private` from `exynos_drm_drv.h` stores command, event, and userptr lists. GEM objects from `exynos_drm_gem.c` are mapped for command-list buffer references. Component bind/unbind plugs G2D into the master DRM device and DMA/IOMMU mapping.

## Risks
This is a large userspace-facing parser. Register validation, command-count limits, and buffer geometry checks are critical to prevent invalid hardware programming or integer overflow. Async runqueue cleanup, file close, suspend, IRQ completion, and hardware reset all interact with shared lists and runtime PM. Userptr pinning and pool accounting can leak or overrun if error paths miss references. `g2d_wait_finish()` uses a timeout and hardware reset, so lost IRQs can complete work with reset side effects.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_G2D`. Runtime signals include version ioctl returning 4.1, command-list creation with GEM and userptr buffers, sync and async exec completion, G2D events, clean file close while work is pending, suspend/resume with idle wait, and no leaks after command-list errors.
