# Research: sources/linux/fs/nfsd/nfs4layouts.c

## Purpose
`nfs4layouts.c` implements NFSD's common pNFS layout state machinery. It maps NFSv4 device IDs to exports, chooses supported layout types for an export, allocates and tracks layout stateids and layout segments, processes layout returns, recalls layouts through callbacks, and coordinates lease breaking and fencing when a client does not return a recalled layout.

## Important APIs and Data Structures
- `struct nfs4_layout` tracks one granted layout segment on a layout stateid through `lo_perstate`, `lo_state`, and `lo_seg`.
- `struct nfs4_layout_stateid` instances are allocated from `nfs4_layout_stateid_cache` and linked per client and per file via `ls_perclnt` and `ls_perfile`.
- `nfsd4_layout_ops[LAYOUT_TYPE_MAX]` is the layout-driver table populated conditionally for flexfiles, block layout, and SCSI layout.
- `struct nfsd4_deviceid_map` entries are stored in `nfsd_devid_hash` and map a small device ID index back to an export fsid.
- `nfsd4_cb_layout_ops` provides callback hooks for `CB_LAYOUTRECALL`.
- `nfsd4_layouts_lm_ops` installs file lease manager callbacks for layout recall and timeout handling.

## Control Flow
- `nfsd4_init_pnfs()` initializes the device-id hash lists and creates slab caches. `nfsd4_exit_pnfs()` destroys caches and frees device-id maps.
- `nfsd4_setup_layout_type()` inspects export flags and superblock operations to mark which pNFS layout types an export can serve.
- `nfsd4_set_deviceid()` ensures the export has an `ex_devid_map`, allocating a unique or shared fsid map when needed, then fills an NFSv4 device ID with fsid index and generation.
- `nfsd4_preprocess_layout_stateid()` validates a client stateid against the current filehandle and layout type. When `create` is true, open/lock/delegation state can be converted into a new layout stateid via `nfsd4_alloc_layout_stateid()`.
- `nfsd4_insert_layout()` first recalls conflicting layout stateids on the same file, then merges the requested segment into existing segments or allocates a new `struct nfs4_layout`. Successful grants bump and return the layout stateid generation.
- `nfsd4_return_file_layouts()` handles `LAYOUTRETURN RETURN_FILE` by trimming or moving overlapping segments to a reap list, marks an empty layout stateid closed, and returns any updated stateid in the response.
- `nfsd4_return_client_layouts()`, `nfsd4_return_all_client_layouts()`, and `nfsd4_return_all_file_layouts()` bulk-return segments for client, fsid/all, or file cleanup paths.
- `nfsd4_recall_file_layout()` marks a layout stateid recalled, increments the file recall counter, holds the stateid, and queues a `CB_LAYOUTRECALL`.
- Callback completion in `nfsd4_cb_layout_done()` polls for layout return for up to two lease periods. On timeout or unexpected failure it invokes layout-driver fencing or the `/sbin/nfsd-recall-failed` helper.
- Lease manager hooks recall layouts on lease break, avoid open-conflict checks, and schedule `nfsd4_layout_fence_worker()` if the break timeout expires and the layout type supports fencing.

## Dependencies
- pNFS support from `pnfs.h`, including layout driver operations, segment types, and layout-specific callbacks.
- NFSD state management for stateid allocation, lookup, reference counting, client/file lists, and callback initialization.
- Kernel file lease APIs: `locks_alloc_lease()`, `kernel_setlease()`, `lease_modify()`, and `lease_manager_operations`.
- Workqueue and delayed-work APIs for fencing retries.
- Export and filehandle metadata for fsid extraction, export flags, and device ID mapping.

## Integration Points
- `nfs4proc.c` calls these helpers from `LAYOUTGET`, `LAYOUTRETURN`, `LAYOUTCOMMIT`, and `GETDEVICEINFO`.
- `nfs4callback.c` encodes and sends the `CB_LAYOUTRECALL` callbacks initialized here.
- Layout drivers such as flexfile, block, and SCSI layout supply `proc_layoutget`, `proc_layoutcommit`, `proc_getdeviceinfo`, `fence_client`, `disable_recalls`, and notification masks through `nfsd4_layout_ops`.
- Client and file cleanup paths call bulk-return helpers to drop outstanding layout state during client expiry, file close, or state teardown.

## Risks
- Layout segment merging/trimming is range-sensitive and intentionally does not split retained segments; partial returns that would require a split are logged and ignored.
- Conflict handling recalls other layout stateids before granting new layouts; races around `fi_lo_recalls`, `ls_recalled`, and list emptiness affect whether grants fail with `nfserr_recallconflict`.
- Lease and fencing code crosses several lifetimes: `nfsd_file`, layout stateid references, delayed work, and file lease ownership. Missing a reference or cancel can produce use-after-free or permanent lease blockage.
- Fencing retry is deliberately indefinite to prevent data corruption, so a failing fencing backend can block access until administrative action.
- Device ID mappings are global hash entries keyed by export fsid; allocation failures surface as layout/device errors even when the export otherwise supports pNFS.

## Test and Build Signals
- Build coverage requires `CONFIG_NFSD_PNFS`; individual driver branches require `CONFIG_NFSD_FLEXFILELAYOUT`, `CONFIG_NFSD_BLOCKLAYOUT`, or `CONFIG_NFSD_SCSILAYOUT`.
- Tests should exercise layout type setup per export, `LAYOUTGET` stateid creation, overlapping segment merge, file/client/all `LAYOUTRETURN`, recall conflict, callback recall completion, and lease-break timeout.
- Fencing behavior needs driver-specific tests for successful fence, failed fence retry, and layout invalidation while the fence worker is pending.
- Tracepoints such as `trace_nfsd_layoutstate_alloc`, `trace_nfsd_layout_recall`, `trace_nfsd_cb_layout_done`, and `trace_nfsd_layout_recall_fail` are primary runtime signals.
