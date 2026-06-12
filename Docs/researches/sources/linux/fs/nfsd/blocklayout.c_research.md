# Research: sources/linux/fs/nfsd/blocklayout.c

## Purpose
This file implements NFSD pNFS block and SCSI layout server operations. It maps file extents to block-device layout extents, returns device information, commits layout updates, and fences SCSI layout clients with persistent reservations.

## Important APIs/data structures
- `bl_layout_ops` and `scsi_layout_ops` are `struct nfsd4_layout_ops` instances.
- `nfsd4_block_proc_layoutget` produces block extents for `LAYOUTGET`.
- `nfsd4_block_proc_getdeviceinfo` and `nfsd4_scsi_proc_getdeviceinfo` return simple block or SCSI device addresses.
- `nfsd4_block_proc_layoutcommit` and `nfsd4_scsi_proc_layoutcommit` decode client updates and call filesystem `commit_blocks`.
- `nfsd4_scsi_fence_client` fences clients via SCSI persistent reservation preempt.

## Control flow
For layoutget, the server rejects requests during grace, checks block alignment and maxcount, allocates a bounded extent array, repeatedly calls filesystem `map_blocks`, and adjusts the returned segment to cover mapped extents. Device info allocates one volume and obtains either filesystem UUID information or SCSI designator plus persistent reservation setup. Layoutcommit decodes opaque layout updates through `blocklayoutxdr.c`, then calls `commit_blocks` with updated timestamps and optional size changes. SCSI recall failure can call `fence_client`, which marks a device fenced in the client xarray and issues PR preempt.

## Dependencies
The file depends on exportfs block operations (`map_blocks`, `commit_blocks`, `get_uuid`), block device and persistent reservation APIs, iomap, NFSD pNFS state, filecache, VFS helpers, grace-period tracking, and XDR helpers from `blocklayoutxdr.c`.

## Integration points
NFSD NFSv4.1 layout code calls the layout ops when block or SCSI layout support is selected. `nfsd/Makefile` links this file for `CONFIG_NFSD_BLOCKLAYOUT` and `CONFIG_NFSD_SCSILAYOUT`. `blocklayoutxdr.h` defines shared layout structures and encode/decode prototypes.

## Risks
Block alignment and extent state are protocol-critical. Granting layouts during grace or with too-small maxcount can break clients. SCSI fencing must avoid infinite retry after commands that may have reached the device. Persistent reservation registration/reservation failures make SCSI layout unavailable. Device IDs are intentionally advertised with notification types to influence client caching.

## Test/build signals
Build signals include `CONFIG_NFSD_BLOCKLAYOUT` and `CONFIG_NFSD_SCSILAYOUT` with block/exportfs support. Runtime validation should cover layoutget on holes, mapped and unwritten extents, minlength behavior, layoutcommit decode/commit, getdeviceinfo for whole devices vs partitions, SCSI PR setup, recall failure fencing, and operation during grace.
