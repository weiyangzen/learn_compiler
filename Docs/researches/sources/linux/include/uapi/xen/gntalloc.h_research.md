# Research: sources/linux/include/uapi/xen/gntalloc.h

## Purpose
This UAPI header defines `/dev/xen/gntalloc`, which allocates local pages and exposes them to other Xen domains through grant references.

## Important APIs/Data Structures
`ioctl_gntalloc_alloc_gref` requests pages for a target domain and returns an mmap index plus grant refs. `ioctl_gntalloc_dealloc_gref` releases refs by index/count. `ioctl_gntalloc_unmap_notify` configures clear-byte and event-channel notifications. `GNTALLOC_FLAG_WRITABLE`, `UNMAP_NOTIFY_CLEAR_BYTE`, and `UNMAP_NOTIFY_SEND_EVENT` describe access/notification behavior.

## Control Flow
Userspace allocates grant refs, mmaps the returned index, communicates refs to another domain, optionally configures unmap notification, and deallocates after peers stop using them.

## Dependencies
It includes `<linux/types.h>` and uses Xen grant/event-channel concepts.

## Integration Points
It integrates with Xen interdomain shared-memory protocols and event channels for cleanup notification.

## Risks
Variable-length grant ref arrays must be sized from `count`. Deallocation while a peer still maps pages requires correct grant lifetime handling.

## Test/Build Signals
Signals include successful grant allocation, mmap at returned index, peer mapping success, and notification delivery on unmap/deallocation.
