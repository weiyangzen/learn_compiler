# Research: sources/linux/fs/nfs/fscache.h

## Purpose
`fscache.h` declares the NFS fscache/netfs interface and provides inline behavior for both enabled and disabled fscache builds. It defines cache coherency auxiliary data, netfs read tracking state, cookie invalidation helpers, and pageio glue helpers.

## Important APIs/data structures
When `CONFIG_NFS_FSCACHE` is enabled, the key structures are:

- `struct nfs_fscache_inode_auxdata`: mtime, ctime, and change-attribute data recorded with cache objects for coherency.
- `struct nfs_netfs_io_data`: refcounted bridge between NFS pageio RPC completions and a single `struct netfs_io_subrequest`.

Important inline functions include:

- `nfs_netfs_get()` and `nfs_netfs_put()` for split-RPC subrequest lifetime.
- `nfs_netfs_inode_init()` to initialize the embedded netfs inode with `nfs_netfs_ops`.
- `nfs_fscache_release_folio()` to wait for cache writeback markers and notify fscache.
- `nfs_fscache_update_auxdata()` to populate coherency data from inode timestamps and NFSv4 change attribute.
- `nfs_fscache_invalidate()` to invalidate a cookie with current auxdata and file size.
- `nfs_server_fscache_state()` to expose a textual mount-state value.
- `nfs_netfs_set_pgio_header()`, `nfs_netfs_set_pageio_descriptor()`, and `nfs_netfs_reset_pageio_descriptor()` to shuttle netfs state through NFS pageio descriptors and headers.

The header also declares functions implemented in `fscache.c`.

## Control flow
With fscache enabled, inode allocation calls `nfs_netfs_inode_init()`. Inode and superblock lifecycle code can call the declared cookie functions. During cached reads, pageio descriptors pass `pg_netfs` into RPC headers; completions call `nfs_netfs_put()`, which only terminates the netfs subrequest on the final RPC completion.

With fscache disabled, all exported operations become no-op stubs or return `-ENOBUFS` for netfs read attempts. This keeps the rest of the NFS client code buildable without conditional logic at each call site.

## Dependencies
The header depends on swap, NFS filesystem/mount structures, NFSv4 mount structures, fscache, and inode version helpers. The enabled path depends on netfs APIs and NFS pageio structures referenced by declarations.

## Integration points
This file is included by `inode.c` and `fscache.c`. It is the compile-time boundary between generic NFS inode/pageio code and optional fscache support. The `nfs_netfs_ops` object declared here is implemented in `fscache.c` and installed into NFS inodes by `nfs_netfs_inode_init()`.

## Risks
The enabled and disabled branches must preserve compatible semantics for callers. In the enabled branch, `nfs_netfs_put()` is responsible for final transferred length clamping and one-time `netfs_read_subreq_terminated()` calls; a refcount bug would corrupt read completion. `nfs_fscache_release_folio()` can block unless current context is kswapd or lacks `__GFP_FS`, so caller context matters. Auxdata must match the coherency assumptions used when cookies are acquired and invalidated.

## Test/build signals
Build signals include successful compilation with `CONFIG_NFS_FSCACHE=y/m` and with it disabled. Runtime signals include `nfs_server_fscache_state()` showing `"yes"` only when a superblock volume exists, fscache invalidation after data invalidation, and netfs reads falling back with `-ENOBUFS` when fscache is not configured or no inode cookie exists.
