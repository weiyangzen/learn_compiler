# Research: sources/linux/fs/smb/server/mgmt/share_config.c

## Purpose
`share_config.c` caches and manages per-share configuration received from the KSMBD userspace IPC daemon. It resolves share paths, stores access masks and flags, parses veto filename patterns, and provides reference-counted lookup for tree connect and VFS paths.

## Important APIs/Data Structures
The file owns a global hash table `shares_table` protected by `shares_table_lock`. Local `struct ksmbd_veto_pattern` stores wildcard veto patterns. Public functions include `ksmbd_share_config_get()`, `ksmbd_share_config_del()`, `__ksmbd_share_config_put()`, and `ksmbd_share_veto_filename()`.

## Control Flow
Lookup first searches the in-kernel share cache under a read lock and increments the share refcount. On miss, `share_config_request()` asks userspace for the share, validates flags and casefolded name, allocates a config, copies path and masks, parses veto-list payload entries, temporarily overrides fsids to validate the path with `kern_path()`, then inserts the share unless another thread already cached it. Put removes and frees the share on last reference.

## Dependencies
It depends on Linux hash tables, rwsems, jhash, parser/namei helpers, Unicode casefolding, IPC transport, user/session types, connection Unicode state, and misc fsid override helpers.

## Integration Points
Tree connect creation calls `ksmbd_share_config_get()` before asking userspace to authorize the connection. VFS code uses the cached path, `vfs_path`, create/directory masks, force uid/gid, share flags, and veto matching. Userspace ABI fields come from `ksmbd_netlink.h`.

## Risks
The payload layout combines veto list and path data, so size handling must remain correct. Path validation uses overridden fsids and must always revert them. Cache replacement on `KSMBD_TREE_CONN_FLAG_UPDATE` depends on deleting stale entries before refetching. Refcount errors could leak share configs or free them while tree connects still reference them.

## Test/Build Signals
Build signals include IPC and management code linking. Runtime signals include share lookup cache hits/misses, case-insensitive share names, invalid share rejection, path access failures, veto pattern matches, stale share update, and repeated tree connect/disconnect refcount cleanup.
