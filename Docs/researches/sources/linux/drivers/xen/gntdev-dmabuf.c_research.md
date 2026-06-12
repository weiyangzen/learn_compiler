# Research: sources/linux/drivers/xen/gntdev-dmabuf.c

## Purpose
This file extends `/dev/xen/gntdev` with dma-buf export and import support, allowing Xen grant-backed memory to be shared through Linux dma-buf file descriptors and allowing imported dma-bufs to be exposed to another Xen domain as grant references.

## Important APIs and Data Structures
`struct gntdev_dmabuf` represents either an exported or imported dma-buf. Export state stores a kref and backing `gntdev_grant_map`; import state stores generated grant refs, an sg table, and a dma-buf attachment. `struct gntdev_dmabuf_priv` tracks per-file export, import, and wait lists. Public ioctl handlers include `gntdev_ioctl_dmabuf_exp_from_refs()`, `gntdev_ioctl_dmabuf_exp_wait_released()`, `gntdev_ioctl_dmabuf_imp_to_refs()`, and `gntdev_ioctl_dmabuf_imp_release()`.

## Control Flow
Export from refs allocates a `gntdev_grant_map`, fills foreign grant refs, maps them into pages, wraps the pages in a dma-buf via `dma_buf_export()`, installs an fd, and keeps the gntdev file alive until release. Export release removes the grant map and signals waiters. Import gets a dma-buf fd, attaches/maps it for bidirectional DMA, converts DMA addresses to GFNs, grants those GFNs to the requested domain, stores refs in the import list, and tears them down on release or file cleanup.

## Dependencies
The file depends on Linux dma-buf APIs, scatter-gather DMA mapping, DMA address translation, Xen grant-table APIs, `gntdev-common.h`, optional DMA allocation support in `gntdev.c`, and non-PV-domain behavior for dma-buf export.

## Integration Points
`gntdev.c` dispatches dma-buf ioctls to this file and initializes/finalizes `gntdev_dmabuf_priv` per open file. The export path uses `gntdev_alloc_map()`, `gntdev_add_map()`, `gntdev_map_grant_pages()`, and `gntdev_put_map()`. The import path creates grant refs through `grant-table.c`.

## Risks
Export is rejected in PV domains. Imported dma-bufs must have zero sg offset and the exact expected page count. Failure paths must detach, unmap, end grants, and put dma-buf references in the right order. The subset source shows duplicated local declarations in map/import helpers, which is a build-risk signal if present in the actual file.

## Test and Build Signals
Build signals include `CONFIG_XEN_GNTDEV_DMABUF`, `CONFIG_DMA_SHARED_BUFFER`, and `MODULE_IMPORT_NS("DMA_BUF")` compatibility. Runtime signals include successful export fd creation from grant refs, wait-for-release completion, import returning grant refs, import release ending foreign access, and clean gntdev file close with outstanding imports released.
