# Research: sources/linux/fs/fuse/fuse_i.h

## Purpose

`fuse_i.h` is the central internal FUSE header. It defines the core in-kernel data model for FUSE inodes, files, requests, queues, devices, mount contexts, connections, and mounts, plus constants, inline helpers, and cross-file function prototypes used by the FUSE filesystem, device transport, directory, file, ioctl, DAX, passthrough, control, and notification code.

## Important APIs and data structures

- Constants define defaults and limits: `FUSE_DEFAULT_MAX_PAGES_PER_REQ`, `FUSE_NOWRITE`, `FUSE_NAME_LOW_MAX`, `FUSE_NAME_MAX`, `FUSE_CTL_NUM_DENTRIES`, and request timeout frequency values.
- Global state declarations include `inval_wq`, `fuse_max_pages_limit`, request timeout knobs, `fuse_conn_list`, `fuse_mutex`, `max_user_bgreq`, and `max_user_congthresh`.
- `struct fuse_inode` embeds `struct inode` and stores FUSE node ID, lookup count, FORGET storage, attribute timeout/version/invalidation mask, original mode/ino, birth time, regular-file writeback state, directory readdir cache state, inode state bits, locks, DAX state, submount lookup state, passthrough backing state, and cached block size.
- `struct fuse_file` stores per-open state: mount, FUSE file handle, kernel handle, node ID, open flags, refcount, writeback list entry, readdir cursor/cache data, poll RB node/waitqueue, I/O mode, passthrough data, and flock state.
- `struct fuse_args`, `struct fuse_args_pages`, `struct fuse_io_args`, and `struct fuse_req` model protocol requests, page-backed I/O, and queued request lifecycle.
- `struct fuse_iqueue`, `struct fuse_pqueue`, and `struct fuse_dev` define pending input, processing, and device queues.
- `struct fuse_fs_context` holds parsed mount options and device/DAX/subtype settings.
- `struct fuse_conn` is the main connection object, containing feature flags negotiated by INIT, queue state, background congestion counters, cache and invalidation flags, limits, mount/device lists, timeout worker state, DAX/passthrough/io_uring state, and synchronization primitives.
- `struct fuse_mount` links one superblock to a shared `fuse_conn`, including submount support.
- Inline helpers map from superblock/inode to `fuse_mount`, `fuse_conn`, `fuse_inode`, and node IDs, validate node IDs, read versions, mark/test bad inodes, allocate folio arrays, and manage sync buckets.

## Control flow

This header does not implement full algorithms, but it defines the contracts all implementation files follow. VFS operation files create `struct fuse_args` with opcodes and argument arrays, submit them through request helpers, and receive results into FUSE protocol structures. Request allocation and queueing code wraps those arguments in `struct fuse_req`, assigns a unique ID, moves requests through pending and processing queues, and completes waiters or callbacks.

Inode control flow begins with `fuse_iget()` creating or finding a `struct fuse_inode`, then operation initializers install file, directory, symlink, or special inode methods. Attribute operations use `fuse_change_attributes()` and invalidation helpers to manage timeout-based coherency. File control flow begins with `fuse_do_open()`/`fuse_file_open()`, then I/O helpers use `struct fuse_io_args` and `struct fuse_io_priv` for direct, cached, async, or writeback paths, and release helpers send `FUSE_RELEASE`.

Mount and connection control flow begins with `fuse_conn_init()` and `fuse_fill_super_common()`, proceeds through `fuse_send_init()` feature negotiation, and ends via `fuse_conn_destroy()`, `fuse_mount_remove()`, and `fuse_mount_destroy()`. Device control flow attaches `struct fuse_dev` objects to `fc->devices` and uses queue callbacks from `struct fuse_iqueue_ops`.

## Dependencies

The header includes the public FUSE UAPI (`linux/fuse.h`) plus Linux VFS, mount, waitqueue, list, spinlock, mm, backing-dev, mutex/rwsem, rbtree, poll, workqueue, kref, xattr, pid namespace, refcount, and user namespace headers. It forward-declares optional subsystem types and provides prototypes for functions implemented in `dir.c`, `file.c`, `inode.c`, device code, ioctl code, xattr/ACL code, DAX code, passthrough/backing code, readdir code, and control/sysctl code.

## Integration points

- `dir.c`, `file.c`, and `inode.c` all include this header and implement many of its prototypes.
- Device transport code uses request, queue, connection, and device structures to communicate with userspace.
- Optional build features hook through macros and prototypes: `CONFIG_FUSE_DAX`, `CONFIG_FUSE_PASSTHROUGH`, `CONFIG_FUSE_IO_URING`, `CONFIG_SYSCTL`, and virtio-fs-related request buffers.
- VFS integration is exposed through declared operations: `fuse_dev_operations`, `fuse_dentry_operations`, xattr handlers, inode initializers, file operations, superblock fill/destroy helpers, and export support.
- Kernel subsystems interact through page cache/writeback, iomap, DAX, poll, locks, idmapped mounts, user namespaces, pid namespaces, backing-dev, sysfs/controlfs, and fs_context parsing.

## Risks

- `struct fuse_conn` contains many negotiated feature bits; adding or using one incorrectly can silently alter behavior across all operation files.
- Lifetime rules are spread across refcounts, RCU, mount lists, device lists, inode lookup counts, background requests, and async callbacks.
- `struct fuse_inode` overlays directory-only and file-only cache state in a union; using the wrong side for an inode type would corrupt state.
- Request argument arrays have fixed small sizes (`in_args[4]`, `out_args[2]`), so extension arguments must stay within bounds.
- Cache coherency depends on `inval_mask`, `i_time`, `attr_version`, `evict_ctr`, writeback cache flags, explicit/auto invalidation flags, and server notifications.
- Conditional inline stubs for passthrough/sysctl/DAX paths must preserve behavior when features are disabled.
- There is visible duplicated field/assignment text in this snapshot, such as `no_control` and `fuse_set_zero_arg0()` assigning size twice; consumers should be alert to generated or merge-introduced duplication.

## Test/build signals

- Build signals: every implementation file must agree with this header's prototypes and structure layouts; optional configs should be compiled both enabled and disabled where possible.
- ABI-adjacent tests should confirm `struct fuse_args` framing matches public `linux/fuse.h` opcodes and request/reply structures.
- Concurrency tests should stress connection abort, mount teardown, device close, background congestion, request timeout, async I/O completion, and inode eviction.
- Cache tests should cover attribute timeout, entry timeout, explicit invalidation, auto invalidation, writeback cache, readdir cache, and lookup count/FORGET accounting.
- Feature-matrix tests should vary DAX, passthrough, io_uring, POSIX ACL, idmapped mounts, export support, submounts, and fuseblk.
