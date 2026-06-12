# Research: sources/linux/net/xdp/xdp_umem.c

## Purpose

`xdp_umem.c` creates and manages AF_XDP UMEM regions: user memory registration, memlock accounting, long-term page pinning, kernel virtual mapping, ID allocation, refcounting, and cleanup.

## Important APIs/Data Structures

- `xdp_umem_create()` allocates an `xdp_umem`, assigns an ID, validates registration, and pins/maps pages.
- `xdp_get_umem()` and `xdp_put_umem()` manage references.
- `xdp_umem_reg()` validates `struct xdp_umem_reg`.
- Internal helpers handle page pinning, memlock accounting, vmap/vunmap, IDA allocation, and deferred cleanup work.

## Control Flow

Socket `XDP_UMEM_REG` calls `xdp_umem_create()`. Registration validates chunk size, flags, alignment, length, headroom, metadata length, and chunk/page counts. Non-privileged callers are charged against `RLIMIT_MEMLOCK`; pages are pinned with `FOLL_LONGTERM | FOLL_WRITE`; pages are vmapped into `umem->addrs`. When the last user drops the UMEM, cleanup can run immediately or via workqueue, unmapping addresses, unpinning dirty pages, unaccounting memlock, freeing the ID, and freeing the object.

## Dependencies

The file depends on mm page pinning, current task memory map, uid accounting, IDA, vmalloc/vmap, XDP UMEM ABI flags from `linux/if_xdp.h`, and internal AF_XDP headers.

## Integration Points

`xsk.c` creates UMEM during setsockopt and shares it across sockets. `xsk_buff_pool.c` consumes `umem->pgs`, `addrs`, chunk layout, flags, and metadata fields to create packet buffers and DMA maps.

## Risks

Long-term page pins and memlock accounting must be balanced on all failure paths. Registration rejects unsupported chunk/headroom/metadata combinations; relaxing those checks would affect descriptor validation and driver DMA assumptions. Deferred cleanup is required when release can occur from contexts where full teardown is unsafe.

## Test/Build Signals

Tests should cover aligned and unaligned UMEM registration, invalid flags, non-page-aligned addresses, chunk-size bounds, memlock failures for unprivileged users, metadata length validation, shared UMEM refcounts, and cleanup after socket close.
