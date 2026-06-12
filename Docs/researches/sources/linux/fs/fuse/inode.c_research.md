# Research: sources/linux/fs/fuse/inode.c

## Purpose

`inode.c` implements FUSE module and filesystem lifecycle, inode allocation/eviction, attribute application, inode lookup by node ID, connection and device allocation, mount option parsing, superblock setup, submount support, export operations, statfs/syncfs, INIT negotiation, and teardown. It is the central mount/connection implementation for both `fuse` and `fuseblk`.

## Important APIs and data structures

- Module/global state includes `fuse_inode_cachep`, `fuse_conn_list`, `fuse_mutex`, `fuse_dev_waitq`, `fuse_max_pages_limit`, request timeout knobs, and background request limit parameters.
- Inode lifetime functions include `fuse_alloc_inode()`, `fuse_free_inode()`, `fuse_evict_inode()`, `fuse_iget()`, `fuse_ilookup()`, `fuse_reverse_inval_inode()`, and `fuse_try_prune_one_inode()`.
- Attribute functions include `fuse_change_attributes_common()`, `fuse_change_attributes()`, `fuse_get_cache_mask()`, and `fuse_fill_attr_from_inode()`.
- Connection/device functions include `fuse_conn_init()`, `fuse_conn_get()`, `fuse_conn_put()`, `fuse_free_conn()`, `fuse_dev_alloc()`, `fuse_dev_install()`, `fuse_dev_alloc_install()`, and `fuse_dev_put()`.
- Mount functions include `fuse_fill_super_common()`, `fuse_init_fs_context_submount()`, `fuse_mount_remove()`, `fuse_conn_destroy()`, and `fuse_mount_destroy()`.
- INIT negotiation is represented by private `struct fuse_init_args`, `fuse_new_init()`, `fuse_send_init()`, `process_init_reply()`, `process_init_limits()`, and timeout helpers.
- VFS integration objects include `fuse_super_operations`, `fuse_export_operations`, `fuse_export_fid_operations`, `fuse_context_ops`, `fuse_context_submount_ops`, `fuse_fs_type`, and optionally `fuseblk_fs_type`.

## Control flow

Module initialization runs `fuse_init()`: initialize the global connection list, create the FUSE inode cache and register filesystems in `fuse_fs_init()`, initialize the device layer, create sysfs mount points, initialize the control filesystem, initialize the dentry invalidation tree, and sanitize global background limits. `fuse_exit()` reverses this by cleaning dentry work, control/sysfs/filesystem/device state, and the inode cache.

Mount setup starts with `fuse_init_fs_context()`, which allocates `struct fuse_fs_context` and installs parser/get-tree operations. `fuse_parse_param()` parses mount options such as `fd`, `rootmode`, `user_id`, `group_id`, `default_permissions`, `allow_other`, `max_read`, `blksize`, `subtype`, `destroy`, `no_control`, `no_force_umount`, and DAX settings. `fuse_get_tree()` allocates a `fuse_conn` and `fuse_mount`, initializes the connection, and creates or reuses a superblock depending on device state and mount type.

`fuse_fill_super_common()` applies superblock defaults, initializes sync buckets, block size, DAX connection state, BDI, POSIX ACL behavior, connection identity and policy flags, root inode/dentry, controlfs registration, global connection list insertion, and device installation. `fuse_fill_super()` then sends `FUSE_INIT` with `fuse_send_init()`.

INIT negotiation builds a `FUSE_INIT` request in `fuse_new_init()` with all kernel-supported capability flags. `process_init_reply()` validates protocol version, applies limits, negotiates feature flags such as async read, atomic truncate, export support, writeback cache, readdirplus, ACLs, explicit invalidation, DAX, passthrough, idmapped mounts, io_uring, and request timeout support, then marks the connection initialized or errored and wakes blocked waiters.

Inode allocation uses a slab cache of `struct fuse_inode`. `fuse_alloc_inode()` initializes private fields, locks, FORGET state, optional DAX state, and optional passthrough backing. `fuse_iget()` handles ordinary hashed inodes and auto-submount pseudo-root inodes, detects stale generation/type reuse, increments lookup counts, initializes VFS operations through `fuse_init_inode()`, and applies attributes. `fuse_evict_inode()` truncates pages, clears the inode, queues required FORGET requests, cleans submount lookup state, bumps the eviction counter for live inodes, and checks regular-file writeback invariants.

Attribute application runs through `fuse_change_attributes_i()` and `fuse_change_attributes_common()`. These sanitize times, convert server UID/GID through the connection user namespace, update mode/nlink/blocks/timestamps/block size/original inode values, preserve local size/mtime/ctime when writeback cache owns them, and invalidate page cache when server size or mtime changes under auto invalidation policy.

Unmount and teardown remove the mount from `fc->mounts`; if it was the last mount, `fuse_conn_destroy()` optionally sends `FUSE_DESTROY`, aborts the connection, waits for abort completion, removes global/controlfs entries, and later drops mount/connection references through `fuse_mount_destroy()` and `fuse_conn_put()`.

## Dependencies

This file includes `fuse_i.h`, `fuse_dev_i.h`, and `dev_uring_i.h`. It uses Linux DAX, page cache, slab, fs_context/fs_parser, statfs, random, exportfs, POSIX ACL, pid/user namespaces, sysfs, module, block-device, BDI, RCU, idr/passthrough, and VFS superblock/inode/export APIs. It calls operation initializers from `dir.c` and `file.c`, device/control/sysctl functions declared in `fuse_i.h`, and optional DAX/passthrough/io_uring helpers.

## Integration points

- `dir.c` and `file.c` depend on the inode and connection objects initialized here and call exported attribute, lookup, locking, mount, and device helpers.
- The FUSE device layer consumes `fuse_conn`, `fuse_dev`, `fuse_iqueue`, and `fuse_pqueue` initialized here.
- Controlfs and sysfs expose active connections from `fuse_conn_list`.
- Export/NFS support uses file-handle encode/decode helpers and `FUSE_LOOKUP`/parent lookup requests.
- Submount support integrates dentry automount from `dir.c` with `fuse_get_tree_submount()` and duplicate-root setup.
- Request timeout support initializes delayed work consumed by request queue timeout checks.

## Risks

- INIT negotiation is broad and feature dense; incorrect validation of flags, limits, or protocol minor versions can enable unsupported behavior or disable required fallbacks.
- Mount teardown combines RCU, refcounts, global lists, controlfs, device references, request abort, and superblock state; ordering mistakes risk use-after-free or stuck requests.
- Lookup count and FORGET accounting across ordinary inodes, submount duplicate roots, eviction races, and failed inode creation is critical for server-side resource management.
- Attribute coherency must account for writeback cache, eviction races, stale server replies, inode generation reuse, and DAX no-cache flags.
- `fuse_fill_super_common()` partially initializes many resources; error paths must free DAX state, dentries, controlfs entries, and connection/device references consistently.
- Global parameters for background limits and request timeout affect all connections and must be sanitized against overflow or unprivileged abuse.
- Export and submount paths can expose stale node IDs if parent lookup, generation, or duplicate root handling is wrong.

## Test/build signals

- Build signals should cover module build, `fuse` and `fuseblk` registration, optional `CONFIG_BLOCK`, `CONFIG_FUSE_DAX`, `CONFIG_FUSE_PASSTHROUGH`, `CONFIG_FUSE_IO_URING`, and `CONFIG_SYSCTL`.
- Mount tests should exercise required options, invalid options, fd reuse, `allow_other`, `default_permissions`, `max_read`, block size, subtype display, idmapped mount negotiation, DAX modes, and fuseblk.
- INIT tests should vary protocol minor versions, short replies, invalid limits, unsupported flags, sync and async init, request timeout negotiation, and connection error paths.
- Inode tests should cover root inode creation, lookup count increments, stale generation/type reuse, bad inode marking, eviction FORGET, submount lookup references, and reverse invalidation.
- Superblock tests should cover statfs, syncfs, BDI setup, export file handles, parent lookup, umount begin abort, destroy request, and last-mount teardown.
- Device tests should cover allocation, install, close/disconnect, virtiofs-style device put without char-device release, and global waitqueue wakeups.
