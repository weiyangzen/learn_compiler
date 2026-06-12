# Research: sources/linux/fs/nfs/fscache.c

## Purpose
`fscache.c` connects the NFS client to the Linux fscache/netfs infrastructure. It creates per-superblock cache volumes, creates per-inode cache cookies for regular files, enables/disables cookies at file open/close time, invalidates cached data when writes occur, and implements netfs read issuance through the existing NFS pageio read path.

## Important APIs/data structures
Important functions include:

- `nfs_fscache_get_super_cookie()` and `nfs_fscache_release_super_cookie()` for cache volume lifetime.
- `nfs_fscache_init_inode()` and `nfs_fscache_clear_inode()` for per-inode cookie lifetime.
- `nfs_fscache_open_file()` and `nfs_fscache_release_file()` for use/unuse of cookies around open files.
- `nfs_netfs_read_folio()` and `nfs_netfs_readahead()` for netfs entry points.
- `nfs_netfs_init_request()`, `nfs_netfs_free_request()`, and `nfs_netfs_issue_read()` for `struct netfs_request_ops`.
- `nfs_netfs_initiate_read()`, `nfs_netfs_folio_unlock()`, and `nfs_netfs_read_completion()` for bridging NFS pageio completions back to netfs subrequests.

The file uses `struct nfs_fscache_inode_auxdata` and `struct nfs_netfs_io_data` declared in `fscache.h`. It exports `const struct netfs_request_ops nfs_netfs_ops`.

## Control flow
Superblock cache setup builds a unique key from the NFS protocol version, minor version, server address, fsid, superblock flags, NFS server flags, transfer sizes, attribute cache timers, auth flavor, and optional fscache uniquifier. That key is passed to `fscache_acquire_volume()`.

Inode setup only creates cookies when a volume exists and the inode is a regular file. The filehandle is used as the cookie index key and auxiliary data records mtime, ctime, and NFSv4 change attribute for coherency. File open calls `fscache_use_cookie()` and invalidates on write opens; file release updates auxiliary data and calls `fscache_unuse_cookie()`.

Netfs read flow starts in `netfs_read_folio()` or `netfs_readahead()`, which call `nfs_netfs_issue_read()` for subrequests. That function initializes an NFS read pageio descriptor, allocates `nfs_netfs_io_data`, iterates the xarray pages in the requested range, adds folios to NFS read pageio, completes the pageio descriptor, and drops the netfs ref. NFS read RPC start and completion call `nfs_netfs_initiate_read()` and `nfs_netfs_read_completion()` to maintain a refcount and terminate the netfs subrequest exactly once.

## Dependencies
This file depends on Linux fscache, netfs, xarray page cache iteration, NFS open contexts, NFS pageio, NFS async read completion ops, and the helper definitions in `fscache.h`.

## Integration points
Integration with inode setup occurs through calls from `inode.c` to `nfs_fscache_init_inode()`, `nfs_fscache_clear_inode()`, and `nfs_fscache_open_file()`. Mount option parsing in `fs_context.c` controls whether fscache is requested and supplies an optional uniquifier. NFS pageio read completion integrates with netfs through `hdr->netfs`, `nfs_netfs_set_pgio_header()`, and `nfs_netfs_read_completion()`.

## Risks
The cache volume key has a fixed maximum length; failure to append all components falls through to cleanup but returns success with no cookie, which can hide why caching is unavailable. Netfs subrequests can be split into multiple NFS RPCs, so `struct nfs_netfs_io_data` refcounting is critical to avoid double termination or leaks. The completion path clamps transferred bytes to the subrequest length to avoid overread warnings. The file also uses deprecated PG_private_2 behavior, flagged in comments, which is a maintenance risk.

## Test/build signals
Build coverage requires `CONFIG_NFS_FSCACHE`; otherwise the header provides stubs. Runtime signals include cache volume acquisition, cookie creation only for regular files, no caching on write-open files after invalidation, netfs reads returning `-ENOBUFS` when no cookie exists, and correct read completion accounting when one netfs subrequest maps to multiple NFS RPCs.
