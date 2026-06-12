# Research: sources/linux/fs/nfs/pnfs.h

## Purpose

`pnfs.h` is the central private interface for the NFS client's pNFS implementation. It declares pNFS layout, device, data-server, commit, and layout-driver structures; exports the functions implemented by `pnfs.c`, `pnfs_dev.c`, and `pnfs_nfs.c`; and supplies inline helpers and no-op fallbacks for builds without NFSv4/pNFS support.

## Important APIs/Data Structures

- `struct nfs4_pnfs_ds_addr` describes one data-server transport address, including sockaddr, netid, transport ID, list node, and printable remote string.
- `struct nfs4_pnfs_ds` caches a data server by address set and network namespace, holding `ds_clp`, refcount, and connection state.
- `struct pnfs_layout_segment` represents one cached layout range with list links, layoutcommit/commit links, range, refcount, sequence number, flags, and parent layout header.
- `enum pnfs_try_status` communicates whether a layout driver attempted direct data-server I/O.
- `struct pnfs_layoutdriver_type` is the layout-driver vtable: driver identity, module owner, setup/clear hooks, layout header/segment allocation, layout insertion, return hooks, pageio ops, commit hooks, data-server/device-id hooks, layoutcommit/layoutstats hooks, and cancel-I/O hook.
- `struct pnfs_commit_ops` abstracts data-server commit-bucket handling.
- `struct pnfs_layout_hdr` is the per-inode layout cache header, containing refs, outstanding layoutget count, layout/return/bulk lists, block/retry state, flags, stateid, return sequence/iomode, layoutcommit state, credential, and inode pointer.
- `struct pnfs_device`, `struct pnfs_devicelist`, and `struct nfs4_deviceid_node` describe GETDEVICEINFO/GETDEVICELIST data and cached device IDs.

## Control Flow

The header itself has no runtime control flow, but its inline helpers encode common pNFS decisions. `pnfs_enabled_sb()` gates behavior on `server->pnfs_curr_ld`. Commit helpers delegate to `pnfs_ds_commit_info` ops only when DS commit state exists. Layout-return policy helpers test layout-driver flags such as `PNFS_LAYOUTRET_ON_SETATTR`, `PNFS_LAYOUTRET_ON_ERROR`, `PNFS_READ_WHOLE_PAGE`, and `PNFS_LAYOUTGET_ON_OPEN`. Range helpers calculate end offsets, lengths, copies, and intersections for layout segment matching. Build-time branches provide real declarations under `CONFIG_NFS_V4` and no-op stubs when NFSv4 is not enabled, while NFSv4.2 layoutstats also has a no-op fallback.

## Dependencies

This header depends on `linux/refcount.h`, `linux/nfs_fs.h`, `linux/nfs_page.h`, and `linux/workqueue.h`. It references many NFS internal structures defined elsewhere, including `struct nfs_server`, `struct nfs_client`, `struct nfs_inode`, `struct nfs_pageio_descriptor`, `struct nfs_pgio_header`, `struct nfs_commit_info`, `struct nfs4_layoutget`, `struct nfs4_layoutreturn_args`, `struct nfs4_layoutcommit_data`, and `struct nfs42_layoutstat_args`. It also depends on NFSv4 layout constants, state IDs, I/O modes, threshold flags, and NFS page/writeback flag definitions.

## Integration Points

`pnfs.c`, `pnfs_dev.c`, and `pnfs_nfs.c` implement the prototypes and share structures declared here. Layout-driver modules include this header to register with `pnfs_register_layoutdriver()` and to provide `struct pnfs_layoutdriver_type` callbacks. Generic NFS read/write and commit code uses inline helpers such as `pnfs_return_layout()`, `pnfs_sync_inode()`, `pnfs_commit_list()`, `pnfs_mark_request_commit()`, `pnfs_scan_commit_lists()`, and `pnfs_recover_commit_reqs()` without needing to know the concrete layout type. Device-id and data-server helpers connect layout-device decoding to cached RPC clients.

## Risks

Because this header is a cross-module contract, structure layout and callback semantics are high-impact. Changing flags, refcount expectations, or layout-driver callback rules can break all layout types. Inline no-op fallbacks must preserve ordinary NFS behavior when pNFS is compiled out. Range helpers use `NFS4_MAX_UINT64` as an unbounded sentinel; overflow or inclusive/exclusive endpoint mistakes can misroute I/O or recalls. Commit helper inlines assume `cinfo->ds` and its ops are valid before delegating, so callers must initialize DS commit info correctly.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_NFS_V4` enabled and disabled, and with NFSv4.2 layoutstats enabled and disabled. Layout-driver modules should compile against the vtable and exported prototypes. Runtime signals are indirect: pNFS mount negotiation, layoutget/read/write/commit/return flows, device-id lookup, DS commit processing, and fallback to ordinary NFS when pNFS is unavailable all depend on this contract.
