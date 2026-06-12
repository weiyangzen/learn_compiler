# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_gmrid_manager.c

## Purpose

`vmwgfx_gmrid_manager.c` implements a TTM resource manager for vmwgfx GMR and MOB IDs. It allocates numeric IDs with an IDA, tracks page usage against device-provided soft limits, expands MOB/GMR page limits when possible, and releases IDs and page accounting when TTM resources are freed.

## Important APIs/data structures

- `struct vmwgfx_gmrid_man` embeds `struct ttm_resource_manager`, a spinlock, an `ida`, maximum ID/page limits, used pages, and a placement type (`VMW_PL_GMR` or `VMW_PL_MOB`).
- `vmw_gmrid_man_get_node()` is the TTM `.alloc` callback. It allocates a `ttm_resource`, allocates an ID, accounts pages, and stores the ID in `res->start`.
- `vmw_gmrid_man_put_node()` is the TTM `.free` callback. It frees the ID, subtracts page usage, finalizes the TTM resource, and frees memory.
- `vmw_gmrid_man_debug()` prints current usage through a DRM printer.
- `vmw_gmrid_man_init()` and `vmw_gmrid_man_fini()` register/unregister the manager with the vmwgfx TTM device for either GMR or MOB placement.

## Control flow

Initialization allocates the manager, initializes TTM resource-manager fields, spinlock, IDA, and limits based on the placement type. GMR uses `dev_priv->max_gmr_ids` and `dev_priv->max_gmr_pages`; MOB uses `VMWGFX_NUM_MOB` and `dev_priv->max_mob_pages`. The manager is installed with `ttm_set_driver_manager()` and marked used.

Allocation creates a generic `ttm_resource`, initializes it from the BO/place, and allocates an ID up to `max_gmr_ids - 1`. Under the manager lock, it adds `PFN_UP(res->size)` to `used_gmr_pages`. If the configured page limit is nonzero and exceeded, the manager treats graphics memory as a soft limit: it warns, tries to double the limit or raise it up to half of system RAM, and only fails with `-ENOSPC` if the new limit would still be invalid. On success, `res->start` becomes the hardware-visible GMR/MOB ID.

Finalization marks the manager unused, evicts all resources through TTM, cleans the resource manager, unregisters it from the TTM device, destroys the IDA, and frees the manager.

## Dependencies

The file depends on `vmwgfx_drv.h` for placement constants, device limits, host-printing, and TTM device access. It uses TTM resource-manager APIs, Linux IDA allocation, spinlocks, `totalram_pages()`, DRM warnings/printers, and page-size accounting macros.

## Integration points

- BO placement in GMR or MOB memory uses this resource manager to allocate the `ttm_resource->start` ID.
- GMR bind/unbind and execbuf relocation code consume the `res->start` value as the GMR/MOB identifier.
- TTM eviction during driver teardown calls the manager free path for all active resources.
- Debug output from TTM can call `vmw_gmrid_man_debug()`.

## Risks

Page accounting and ID allocation must remain paired; failures after ID allocation must free the ID and undo page usage. The soft-limit expansion logic can permit large memory usage, so regressions may overcommit guest memory or fail workloads that previously relied on expansion. `used_gmr_pages` is a 32-bit value, so very large aggregate resource sizes need attention. Initialization with the wrong placement type triggers `BUG()`, making caller validation important.

## Test/build signals

Build signals include TTM resource-manager API compatibility and IDA availability. Runtime signals include successful allocation/free of GMR and MOB BO placements, limit expansion warnings under memory pressure, clean `vmw_gmrid_man_fini()` after all resources are evicted, accurate TTM debug output, and no ID reuse while a resource remains active.
