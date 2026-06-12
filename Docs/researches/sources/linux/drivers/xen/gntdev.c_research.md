# Research: sources/linux/drivers/xen/gntdev.c

## Purpose
This file implements `/dev/xen/gntdev`, allowing userspace to map grant references from other domains, unmap them, receive unmap notifications, perform grant-copy operations, and optionally bridge mappings into dma-buf.

## Important APIs and Data Structures
`struct gntdev_copy_batch` batches `GNTTABOP_copy` operations and pinned userspace pages. The core mapping object is `struct gntdev_grant_map` from `gntdev-common.h`. Major operations include `gntdev_alloc_map()`, `gntdev_add_map()`, `gntdev_put_map()`, `gntdev_map_grant_pages()`, `unmap_grant_pages()`, `gntdev_mmap()`, and ioctl handlers for map, unmap, offset lookup, notify, grant copy, and optional dma-buf operations.

## Control Flow
Map ioctl copies grant refs from userspace, allocates backing pages, and assigns a file offset. `mmap()` finds the map, validates access mode, sets VMA flags, installs MMU interval notification for PV guests, prepares PTE-based map ops if needed, performs grant-table map hypercalls, and maps pages into userspace for non-PV guests. VMA invalidation or close schedules async unmap through `gnttab_unmap_refs_async()`. Grant-copy ioctls translate local userspace buffers or foreign refs into batched `gnttab_copy` hypercalls.

## Dependencies
The file depends on Xen grant-table map/unmap/copy APIs, event-channel notifications, Xen balloon/unpopulated page allocation, Linux miscdevice and VM APIs, MMU interval notifiers, user-page pinning, workqueues, and optional DMA/dma-buf configuration.

## Integration Points
It is the primary consumer of `grant-table.c` map/unmap helpers for userspace. `gntdev-dmabuf.c` uses its map allocation and grant mapping functions. `gntalloc.c` documents gntdev as the corresponding userspace mapper for grant refs allocated by another domain.

## Risks
Lifetime is complex: maps can be referenced by file lists, VMAs, asynchronous unmap callbacks, and dma-bufs. PV guests pass PTE addresses to Xen and rely on MMU interval notifiers to avoid stale PTE use. Grant unmap can be delayed while pages remain referenced. Notify events need correct `evtchn_get()/put()` pairing. The subset source shows a duplicated `return;` in `gntdev_put_map()`, which is a build-risk signal if present.

## Test and Build Signals
Build signals include `CONFIG_XEN`, grant-table support, MMU notifier APIs, and optional `CONFIG_XEN_GNTDEV_DMABUF`/`CONFIG_XEN_GRANT_DMA_ALLOC`. Runtime signals include `/dev/xen/gntdev` registration, successful map/mmap/unmap of grant refs, correct read-only enforcement, grant-copy status reporting, unmap notification delivery, PV invalidation cleanup, and no negative `live_grants` warnings.
