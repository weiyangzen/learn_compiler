# Research: sources/linux/drivers/xen/gntdev-common.h

## Purpose
This header defines common state shared by the Xen grant device core and its dma-buf extension.

## Important APIs and Data Structures
`struct gntdev_priv` is the per-file context containing grant maps, locks, copy-batch cache, optional DMA allocation device, and optional dma-buf private state. `struct gntdev_grant_map` describes one mapping: grant refs, map/unmap hypercall arrays, pages, MMU notifier state, optional DMA allocation metadata, unmap notification, live-grant count, and async unmap work data. `struct gntdev_unmap_notify` stores clear-byte and event notification settings.

## Control Flow
The header does not implement behavior, but it establishes ownership rules used by `gntdev.c` and `gntdev-dmabuf.c`: maps are linked in `gntdev_priv.maps`, reference-counted via `users`, mapped/unmapped through grant-table arrays, and optionally backed by DMA-capable pages.

## Dependencies
It depends on Linux MM/MMU interval notifier types, Xen event-channel types, Xen grant-table interfaces, and optional `CONFIG_XEN_GRANT_DMA_ALLOC` and `CONFIG_XEN_GNTDEV_DMABUF` fields.

## Integration Points
`gntdev.c` implements allocation, mapping, unmapping, ioctls, and mmap around these structures. `gntdev-dmabuf.c` reuses `gntdev_grant_map` for exported dma-bufs and stores its private state through `gntdev_priv.dmabuf_priv`.

## Risks
The structures are shared across asynchronous unmap callbacks, VMA close, file release, and dma-buf release, so reference counting and lock ownership must be consistent. Optional fields depend on kernel config, so users must guard accesses with the same config symbols.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_XEN_GRANT_DMA_ALLOC` and `CONFIG_XEN_GNTDEV_DMABUF`. Runtime signals are indirect: gntdev mmap, grant copy, async unmap, unmap notification, and dma-buf export/import all use these structures without lifetime warnings or leaks.
