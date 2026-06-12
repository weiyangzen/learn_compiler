# Research: sources/linux/fs/smb/client/fscache.c

## Purpose

`fscache.c` implements CIFS integration with the Linux FS-Cache API when `CONFIG_CIFS_FSCACHE` is enabled. It creates and releases cache volumes for SMB tree connections, creates and releases inode cookies for regular file caching, and supplies coherency data so cached data can be validated against server-side metadata.

## Important APIs/data structures

- `struct cifs_fscache_inode_key` is the inode cache key. Its fields are server `uniqueid`, server creation time, and file type; the comment requires it to match comparisons used by inode lookup.
- `struct cifs_fscache_volume_coherency_data` and `struct cifs_fscache_inode_coherency_data` are defined in `fscache.h` and populated here or by inline helpers.
- `cifs_fscache_get_super_cookie()` acquires a per-tree-connection `struct fscache_volume`.
- `cifs_fscache_release_super_cookie()` relinquishes the tree connection's fscache volume.
- `cifs_fscache_get_inode_cookie()` acquires an inode-level `struct fscache_cookie` under the tree's volume.
- `cifs_fscache_unuse_inode_cookie()` updates or simply unuses an inode cookie.
- `cifs_fscache_release_inode_cookie()` relinquishes and clears the inode cookie.

## Control flow

Volume acquisition first checks `tcon->fscache_acquired`, then serializes with `tcon->fscache_lock` to avoid duplicate acquisition. It validates that the server destination address is IPv4 or IPv6, extracts the share name from `tcon->tree_name`, replaces `/` in the share name with `;`, constructs a key of the form `cifs,<server-address>,<share>`, fills volume coherency from `tcon->resource_id`, `vol_create_time`, and `vol_serial_number`, then calls `fscache_acquire_volume()`. A busy key is reported and traced as a collision but returns success with a NULL volume cookie.

Volume release fills current coherency data and calls `fscache_relinquish_volume()` before clearing `tcon->fscache`.

Inode cookie acquisition builds `cifs_fscache_inode_key` from `cifsInodeInfo` identity fields and the inode mode's file type, fills coherency from inode ctime/mtime via `cifs_fscache_fill_coherency()`, and calls `fscache_acquire_cookie()` with the current inode size. If a cookie is returned, `mapping_set_release_always()` ensures folio release callbacks are made.

Unuse either sends updated coherency and size when `update` is true, or unuses the cookie without coherency data. Release relinquishes the cookie and clears `cifsi->netfs.cache`.

## Dependencies

The file depends on `fscache.h`, CIFS core structures, debug logging, CIFS superblock helpers, CIFS prototypes such as `extract_sharename()`, Linux fscache APIs, netfs inode cookie storage, and SMB3 tcon tracepoints. It assumes `tcon->ses->server->dstaddr` is stable enough to key the cache volume during acquisition.

## Integration points

- Mount/tree connection setup calls `cifs_fscache_get_super_cookie()` when fscache is enabled for the mount.
- Tree connection teardown calls `cifs_fscache_release_super_cookie()`.
- Inode setup calls `cifs_fscache_get_inode_cookie()` to attach an FS-Cache cookie to `CIFS_I(inode)->netfs.cache`.
- File open/close and I/O paths in `file.c` use the inode cookie with `fscache_use_cookie()`, `cifs_fscache_unuse_inode_cookie()`, and cache invalidation helpers.
- Netfs page-cache operations rely on the cookie stored in the CIFS netfs inode state.

## Risks

- The volume key must be unique and stable. Address formatting, share-name extraction, and slash replacement all affect collision behavior.
- `tcon->fscache_acquired` is set before all allocation work completes, so later callers will not retry acquisition after some failures unless higher-level code resets state.
- `-EBUSY` volume acquisition is treated as a nonfatal collision with no cache volume; callers must tolerate `tcon->fscache == NULL`.
- Inode key composition must remain consistent with inode lookup; divergence could alias or split cache entries incorrectly.
- Coherency only uses selected volume and inode metadata, so server behavior that changes content without expected time/ID changes can still lead to stale cache risk.

## Test/build signals

- Build requires `CONFIG_CIFS_FSCACHE`; the disabled configuration is covered by stubs in `fscache.h`.
- Tests should cover volume acquisition/release, duplicate volume key collision, IPv4 and IPv6 server addresses, unsupported address family rejection, share names containing `/`, inode cookie acquisition/release, unuse with and without coherency update, and write/direct-I/O invalidation paths through callers.
- Trace signals include `netfs_trace_tcon_ref_see_fscache_okay`, collision, and relinquish events, plus CIFS FYI/VFS debug messages.
