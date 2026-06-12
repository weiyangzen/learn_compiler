# Research: sources/linux/fs/nfs/pnfs_dev.c

## Purpose

`pnfs_dev.c` implements the pNFS device-ID cache. Device IDs are scoped by NFS client and layout type, looked up with RCU, filled by GETDEVICEINFO when missing, inserted into a global hash table, reference-counted, marked unavailable or invalid, deleted individually, and purged for a client during pNFS teardown or lease/state recovery.

## Important APIs/Data Structures

- `nfs4_deviceid_cache` is a fixed-size hash table of `struct nfs4_deviceid_node`, using 5 hash bits.
- `nfs4_deviceid_lock` protects hash-table insertion, deletion, and purge operations.
- `nfs4_deviceid_hash()` hashes the 16-byte NFSv4 device ID.
- `_lookup_deviceid()` searches one hash bucket by layout driver, NFS client, and device ID.
- `nfs4_get_device_info()` allocates GETDEVICEINFO response pages, calls `nfs4_proc_getdeviceinfo()`, and lets the active layout driver decode the reply through `alloc_deviceid_node()`.
- Public APIs include `nfs4_find_get_deviceid()`, `nfs4_delete_deviceid()`, `nfs4_init_deviceid_node()`, `nfs4_put_deviceid_node()`, `nfs4_mark_deviceid_available()`, `nfs4_mark_deviceid_unavailable()`, `nfs4_test_deviceid_unavailable()`, `nfs4_deviceid_purge_client()`, and `nfs4_deviceid_mark_client_invalid()`.

## Control Flow

Lookup begins in `nfs4_find_get_deviceid()`. It hashes the requested ID and performs an RCU lookup with `__nfs4_find_get_deviceid()`, taking a reference only if the node is still live. On a cache miss, it calls `nfs4_get_device_info()`, which allocates a `pnfs_device`, response page vector, and response pages, sends GETDEVICEINFO, and asks the current layout driver to allocate/decode a device node. The caller then takes `nfs4_deviceid_lock`, repeats lookup to handle races, either frees the duplicate decoded node or inserts the new one with an extra cache reference.

Deletion removes a node from the hash under `nfs4_deviceid_lock`, clears the nocache flag, and drops the cache reference through `nfs4_put_deviceid_node()`. `nfs4_put_deviceid_node()` frees nodes when their reference count reaches zero through the layout driver's `free_deviceid_node()` hook. Nocache nodes trigger explicit deletion when their refcount is about to drop to the cache-only reference. Client purge walks each hash bucket, unhashes matching client nodes into a temporary list, then drops references outside the lock. Unavailability uses a timestamp and `PNFS_DEVICE_RETRY_TIMEOUT` to suppress immediate retry after a temporary device problem.

## Dependencies

The file depends on NFSv4 session data for GETDEVICEINFO max response sizing, pNFS structures and callbacks from `pnfs.h`, NFSv4 procedure `nfs4_proc_getdeviceinfo()`, page allocation helpers, RCU hlist APIs, atomic reference counts, spinlocks, jiffies/time helpers, and tracepoints from `nfs4trace.h`. The active layout driver must provide `alloc_deviceid_node()` and `free_deviceid_node()`.

## Integration Points

Layout drivers call `nfs4_find_get_deviceid()` when a layout segment references a device ID and call `nfs4_put_deviceid_node()` when done. Layout-driver decode code normally calls `nfs4_init_deviceid_node()` before filling driver-private device fields. pNFS teardown and state recovery call `nfs4_deviceid_purge_client()` and `nfs4_deviceid_mark_client_invalid()`. `pnfs.c` invokes purge from `unset_pnfs_layoutdriver()` when the last MDS reference drops and from full layout destruction after client state loss.

## Risks

The main risks are cache races and reference balancing. RCU lookup must not return nodes whose refcount has reached zero. Insert-after-GETDEVICEINFO races are handled by a second lookup under the spinlock; removing that pattern would allow duplicate device nodes. Nocache handling is subtle because the cache reference and last user reference interact with `nfs4_delete_deviceid()`. Temporary unavailability depends on jiffies and memory barriers; stale flag visibility can cause either premature retry storms or overlong device suppression. GETDEVICEINFO page allocation must free partially allocated pages on all failure paths.

## Test/Build Signals

Build signals are successful linkage of the exported device-id helpers and tracepoints. Runtime validation should cover cache hit and miss, concurrent lookups for the same device ID, GETDEVICEINFO decode failure, nocache device deletion, temporary-unavailable retry timeout, client purge, and invalidation after state loss. Tracepoints such as `nfs4_find_deviceid` and `nfs4_deviceid_free` provide useful signals for cache behavior.
