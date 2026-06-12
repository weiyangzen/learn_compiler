# Research: sources/linux/fs/nfs/filelayout/filelayoutdev.c

## Purpose
`filelayoutdev.c` decodes pNFS files-layout device information, manages file-layout deviceid lifetime, maps file offsets to stripe and data-server indexes, selects data-server filehandles, and prepares data-server connections.

## Important APIs and Data Structures
Public functions for the layout driver are `nfs4_fl_alloc_deviceid_node()`, `nfs4_fl_free_deviceid()`, `nfs4_fl_put_deviceid()`, `nfs4_fl_calc_j_index()`, `nfs4_fl_calc_ds_index()`, `nfs4_fl_select_ds_fh()`, and `nfs4_fl_prepare_ds()`. Module parameters `dataserver_timeo` and `dataserver_retrans` tune DS RPC timeout and retry behavior.

The main structure manipulated here is `struct nfs4_file_layout_dsaddr`, which owns the decoded stripe-index array and referenced data-server list. Temporary decode state includes XDR streams, scratch folios, decoded multipath address lists, and `struct nfs4_pnfs_ds_addr` nodes.

## Control Flow
`nfs4_fl_alloc_deviceid_node()` initializes an XDR stream over GETDEVICEINFO pages, reads the stripe count, validates it against `NFS4_PNFS_MAX_STRIPE_CNT`, decodes stripe indices into a compact `u8` array, reads the multipath list count, validates it against `NFS4_PNFS_MAX_MULTI_CNT`, checks that all stripe indices are within the DS count, allocates the flexible `dsaddr`, and decodes each multipath DS address list. Each non-empty address list is added to the pNFS data-server cache via `nfs4_pnfs_ds_add()`.

`nfs4_fl_free_deviceid()` drops references to every data server, frees stripe indices, and RCU-frees the deviceid object. `nfs4_fl_put_deviceid()` releases the generic deviceid node reference.

Stripe mapping uses `nfs4_fl_calc_j_index()` to compute `(offset - pattern_offset) / stripe_unit + first_stripe_index` modulo stripe count, then `nfs4_fl_calc_ds_index()` to map that stripe slot through `stripe_indices`. `nfs4_fl_select_ds_fh()` chooses the correct filehandle for sparse or dense layouts, returning NULL for sparse layouts with zero DS filehandles so callers use the MDS OPEN filehandle. `nfs4_fl_prepare_ds()` verifies a DS exists, connects it if needed with the module timeout/retrans settings, marks the device unavailable on connection failure, and returns NULL if the DS/client/device is unavailable.

## Dependencies
The file depends on pNFS deviceid infrastructure, NFSv4 session/data-server helpers, XDR decode APIs, kernel folios, NFS server/client network state, tracepoints, and the shared declarations in `filelayout.h`. It calls helpers such as `nfs4_decode_mp_ds_addr()`, `nfs4_pnfs_ds_add()`, `nfs4_pnfs_ds_connect()`, `nfs4_mark_deviceid_unavailable()`, and `pnfs_generic_mark_devid_invalid()`.

## Integration Points
`filelayout.c` calls these helpers while checking layout deviceids and routing read/write/commit traffic. The pNFS deviceid cache calls the allocation/free functions through `filelayout_type`. The DS connection path integrates server mount state, network namespace state, data-server address caches, and NFSv4 minor version/session setup.

## Risks
Malformed GETDEVICEINFO payloads can otherwise create out-of-bounds stripe or DS indexes, so the count and max-index checks are central. The `u8` stripe-index storage depends on enforcing the 256 multipath limit. Decode error paths must drain partially decoded address lists and free partially initialized `dsaddr` objects without double-freeing `stripe_indices`. `nfs4_fl_prepare_ds()` must correctly mark deviceids invalid/unavailable so higher layers can fall back to the MDS instead of repeatedly trying broken data servers.

## Test and Build Signals
Build signals come from compiling the file-layout module. Runtime tests should cover valid and malformed GETDEVICEINFO replies, stripe counts near limits, multipath counts near limits, sparse layouts with zero/one/many filehandles, dense layouts, DS cache reuse, DS connection failure, deviceid invalidation, and module parameter effects on DS timeout/retry behavior. Trace `trace_fl_getdevinfo` should show decoded data-server endpoints.
