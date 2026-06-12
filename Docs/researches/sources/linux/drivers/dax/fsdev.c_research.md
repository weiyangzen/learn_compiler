# Research: sources/linux/drivers/dax/fsdev.c

## Purpose

This file provides an fs-dax-compatible devdax driver. Unlike `device.c`, it leaves folios in an order-0 state so filesystems can build compound folios dynamically, and it exposes dax operations suitable for fs-dax and iomap rather than direct `mmap()` access.

## Important APIs/Data Structures

- Access helpers are `__fsdev_dax_direct_access()`, `fsdev_dax_direct_access()`, `fsdev_dax_zero_page_range()`, and `fsdev_dax_recovery_write()`.
- Memory-failure integration uses `fsdev_pagemap_memory_failure()` and `fsdev_pagemap_ops`.
- State hygiene is handled by `fsdev_clear_folio_state()` and its devm cleanup action.
- `fsdev_dax_probe()` is the main bind path, and `struct dax_device_driver fsdev_dax_driver` registers type `DAXDRV_FSDEV_TYPE`.

## Control Flow

- Probe allocates or validates the pgmap, reserves each range, computes and caches total size, and maps the memory as `MEMORY_DEVICE_FS_DAX` without setting `vmemmap_shift`.
- It clears any stale folio state that might have been left by another devdax-style driver, adds the character device, installs dax operations with `dax_set_ops()`, and marks the dax device alive.
- Filesystem consumers later use the installed dax ops for direct access, zeroing, recovery writes, and memory-failure callbacks rather than the `mmap()` path from `device.c`.

## Dependencies

- Generic DAX core from `dax-private.h` and `bus.h`.
- `memremap`, `pagemap`, iomap-adjacent dax ops, and copy/flush helpers.

## Integration Points

- Intended to bind devdax instances that will be used by fs-dax filesystems through `fs_dax_get()` support in `super.c`.
- Shares the same source devices with `device.c` and `kmem.c`, but exposes a different access model.

## Risks

- This driver explicitly exists to avoid preinitialized compound folio state; mixing it incorrectly with `device.c` or not clearing stale folio metadata would break filesystem expectations.
- `dax_set_ops()` is exclusive, so the ordering of who binds first matters.
- The non-zero data-offset handling is subtle and depends on pgmap-vs-range layout consistency.

## Test/Build Signals

- Build signal: the file is only useful when `DEV_DAX_FSDEV` is enabled and the DAX core exports the newer ops/liveness helpers.
- Runtime signal: successful fs-dax holder attachment, correct direct-access behavior, and clean rebinds between fsdev and other DAX drivers validate the implementation.

