# Research: sources/linux/fs/nfs/blocklayout/blocklayout.h

## Purpose
`blocklayout.h` defines private data structures, constants, helper casts, and cross-file prototypes for the NFSv4.1 pNFS block layout driver.

## Important APIs/Data Structures
- Constants define page/sector conversion, max UUID/device counts, and UUID length cap.
- `struct pnfs_block_volume` models simple, slice, concat, stripe, and SCSI volume descriptions.
- `struct pnfs_block_dev_map` and `struct pnfs_block_dev` describe block-device mapping and device tree nodes.
- `struct pnfs_block_extent` records file-to-volume extents in sectors and state flags.
- `struct pnfs_block_layout` extends `pnfs_layout_hdr` with read/write extent RB trees, lock, SCSI-layout flag, and last-written byte.
- Prototypes connect `dev.c`, `extent_tree.c`, and `rpc_pipefs.c` to `blocklayout.c`.

## Control Flow
No executable flow beyond inline container casts `BLK_LO2EXT()` and `BLK_LSEG2EXT()`. Runtime behavior is defined by the implementation files that consume these structures.

## Dependencies
Includes device-mapper, NFS FS, rpc_pipefs, NFSv4, pNFS, and NFS net namespace headers. It depends on NFS protocol enums such as `pnfs_block_volume_type`, `pnfs_block_extent_state`, SCSI designator enums, and pNFS layout types.

## Integration Points
Shared by blocklayout implementation files. Device discovery/registration, extent tree lookup/commit, rpc_pipefs device resolution, and layoutdriver callbacks all exchange these structures.

## Risks
Extent fields are in 512-byte sectors, while many NFS APIs use bytes; callers must convert carefully. Fixed caps for UUIDs/devices protect against unbounded allocation but can reject complex server layouts. Device maps include block_device pointers and file references, so ownership rules across `dev.c` and layout callbacks are critical.

## Test/Build Signals
Build signals include successful compilation of all blocklayout objects with consistent prototypes. Runtime signals include successful GETDEVICEINFO/device registration, extent tree insertion/lookup, and correct handling of block and SCSI layout registrations.
