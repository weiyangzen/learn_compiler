# Research: sources/linux/include/uapi/xen/gntdev.h

## Purpose
This UAPI header defines `/dev/xen/gntdev`, the userspace interface for mapping, copying, and exporting/importing Xen grant references, including dma-buf integration.

## Important APIs/Data Structures
Main structs include `ioctl_gntdev_map_grant_ref`, `unmap_grant_ref`, `get_offset_for_vaddr`, `set_max_grants`, `unmap_notify`, `gntdev_grant_copy_segment`, `ioctl_gntdev_grant_copy`, and dma-buf import/export structs. Flags include unmap notification flags and DMA allocation flags.

## Control Flow
Userspace inserts grant refs, mmaps the returned opaque index, uses grant-copy for local/foreign copies, and optionally exports/imports grant-backed dma-bufs with wait/release ioctls.

## Dependencies
It includes `<linux/types.h>` and relies on Xen `domid_t`, `grant_ref_t`, `GNTCOPY_*`, and `GNTST_*` definitions from the broader Xen ABI.

## Integration Points
It integrates with Xen device models, graphics/display sharing via dma-buf, and interdomain memory-sharing protocols.

## Risks
Mapping offsets are opaque except initial zero behavior. Variable arrays require careful count validation. dma-buf lifetime and grant lifetime can diverge, so release waits and cleanup are security-sensitive.

## Test/Build Signals
Signals include mapping/unmapping grants, correct `GET_OFFSET_FOR_VADDR`, segment copy statuses, dma-buf fd creation, and release wait behavior.
