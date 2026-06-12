# Research: sources/linux/fs/btrfs/send.c

## Purpose
This file implements the kernel side of Btrfs send stream generation. Its exported entry point, `btrfs_ioctl_send()`, validates a read-only send root, optional parent root, and optional clone roots, then emits a serialized stream of subvolume, filesystem object, metadata, xattr, extent, clone, fallocate, compressed-write, verity, and end commands to a writable file descriptor.

The implementation supports both full sends and incremental sends. Full send walks every item in the send root as new content. Incremental send compares the send root against a parent root and translates key-level tree differences into a receive-order-safe command stream.

## Important APIs/Data Structures
- `long btrfs_ioctl_send(struct btrfs_root *send_root, const struct btrfs_ioctl_send_args *arg)` is the externally visible ioctl helper declared by `send.h`.
- `struct send_ctx` is the central state object. It owns the output file, command buffer, protocol version, send/parent/clone roots, current comparison paths, relocation generation tracking, current inode state, pending reference lists, path caches, directory move trees, clone backref cache, directory-created cache, delayed-utimes cache, and reusable current-inode path.
- `struct fs_path` and `struct __fs_path` are private dynamic path builders with inline storage, support for reversed paths, and helpers such as `fs_path_add()`, `fs_path_copy()`, and `fs_path_unreverse()`.
- `struct clone_root` records a candidate clone source root, inode, offset, byte count, and whether a usable backreference was found for the current extent.
- `struct backref_cache_entry` caches which clone-root IDs can reach a leaf so repeated extent clone searches avoid full backreference walks.
- `struct pending_dir_move`, `struct waiting_dir_move`, and `struct orphan_dir_info` model delayed directory renames/removals needed when incremental send order would otherwise conflict with receive-side namespace constraints.
- `struct recorded_ref` lists and red-black trees hold new and deleted inode refs until `process_recorded_refs()` can process them in a safe order.
- Stream emission is centralized through `begin_cmd()`, `tlv_put*()` helpers, `put_data_header()`, and `send_cmd()`, which fill `struct btrfs_cmd_header`, append TLV attributes, compute CRC32C, and write with `kernel_write()`.

## Control Flow
`btrfs_ioctl_send()` starts by requiring `CAP_SYS_ADMIN`, a live read-only send root, no dedupe in progress, supported flags, a writable send fd, and a compatible stream version. It allocates `send_ctx`, initializes path/ref/cache state, copies clone source IDs from userspace, gets and pins clone/parent roots, appends the send root as an allowed clone source, sorts clone roots for bsearch, flushes delalloc, ensures commit roots are current, and calls `send_subvol()`.

`send_subvol()` optionally emits the stream header, emits the initial `SUBVOL` or `SNAPSHOT` command through `send_subvol_begin()`, then chooses the traversal mode. Without a parent root, `full_send_tree()` scans the send root from `BTRFS_FIRST_FREE_OBJECTID` and treats every item as new. With a parent root, `btrfs_compare_trees()` walks both commit roots, skips shared subtrees by comparing block pointers/generations, clones leaves before releasing `commit_root_sem`, and calls `changed_cb()` for new, deleted, changed, or same leaf items.

`changed_cb()` finishes the previous inode when necessary, ignores non-filesystem objects, then dispatches by key type. Inode items update the current inode state through `changed_inode()`. Inode refs are recorded by `changed_ref()` for later ordered processing. Xattrs are emitted by `changed_xattr()`. File extents flow through `changed_extent()` and `process_extent()`. Verity descriptor items mark the inode for an eventual `ENABLE_VERITY` command.

`finish_inode_if_needed()` is the per-inode drain point. It processes recorded refs, advances send progress when possible, emits missing holes, truncates, ownership/mode/fileattr updates, verity enablement, capabilities, child directory moves, and utimes. Directory utimes can be cached until later so directory timestamps are emitted after children have been populated.

File data emission chooses between update-extent notifications, holes, clone commands, raw writes, and encoded writes. `find_extent_clone()` walks extent backreferences via `iterate_extent_inodes()` and the clone-root table; `send_clone()` emits clone commands when a receive-side-safe source exists. `send_extent_data()` emits compressed `ENCODED_WRITE` commands when requested and protocol support exists, otherwise reads file data into the send buffer and emits `WRITE`.

Cleanup in `btrfs_ioctl_send()` drains pending directory state, decrements `send_in_progress` on all roots, drops root/file references, frees command buffers and caches, closes any current inode, and returns the first error encountered. On success it optionally emits cached directory utimes and the final `END` command.

## Dependencies
The file depends on the wire-format definitions in `send.h` and Btrfs internals for btree search, commit roots, extent buffers, backreference walking, inode metadata accessors, directory items, file extent items, transactions, compression, verity, ioctl arguments, and LRU caches. Kernel dependencies include VFS files/inodes, `kernel_write()`, folios and readahead, xattrs and POSIX ACL names, radix/tree utilities, red-black trees, sorting/bsearch, vmalloc/kvmalloc allocation, CRC32C, capabilities, fallocate flags, and fs-verity descriptor structures.

## Integration Points
- The ioctl layer calls `btrfs_ioctl_send()` with a prepared `btrfs_root` and userspace `btrfs_ioctl_send_args`.
- Userspace receives the byte stream through `arg->send_fd`; command numbers and attributes must match `send.h` and the receive-side stream parser.
- Snapshot and subvolume root metadata supplies UUIDs, received UUIDs, and ctransids for `SUBVOL`, `SNAPSHOT`, and `CLONE` commands.
- Backreference walking from `backref.h` is used to preserve sharing through clone commands where possible.
- Compression and encoded read helpers supply protocol v2 compressed stream data when `BTRFS_SEND_FLAG_COMPRESSED` is set.
- Fs-verity integration emits protocol v3 `ENABLE_VERITY` commands when the stream version supports them.
- Root state integration uses `send_in_progress`, `dedupe_in_progress`, delalloc flushing, commit root freshness, and relocation generation checks to avoid racing with writeback, dedupe, deletion, snapshotting, or block-group relocation.

## Risks
- Receive ordering is delicate. Hard links, overwritten references, orphan names, delayed directory moves, and delayed rmdir decisions must be emitted in an order that keeps paths valid on the receiver.
- The compare walker deliberately releases `commit_root_sem` before writing to the output fd to avoid deadlocks, so it relies on cloned extent buffers, relocation checks, and restart logic to avoid stale metadata or stale disk bytenrs.
- Protocol compatibility is strict. Version 1 has a fixed 64 KiB command buffer and length-bearing data TLVs; version 2 changes data length handling and adds fallocate/fileattr/encoded-write; version 3 adds verity. Emitting a command outside `proto_cmd_ok()` would create an unreadable stream.
- Clone optimization is opportunistic and must reject sources that appear after the current receive position, overlap the current unprocessed extent, exceed expensive backref limits, or become stale after relocation.
- `BTRFS_SEND_A_DATA` must be the final attribute in a command. `sctx->put_data` guards this, and violations become `-EINVAL` or `-EOVERFLOW`.
- Memory pressure can disable optional caches or fail the operation. The main buffers, clone tables, path builders, xattr buffers, encoded-write page array, and verity descriptor all have explicit error paths.
- Orphan inodes and reused inode generations require special handling; otherwise the stream might attempt to delete/recreate the root directory, miss unlink operations, or confuse two different inodes sharing an inode number.

## Test/Build Signals
- Build signals include successful compilation with `send.h` protocol constants, Btrfs accessor prototypes, backreference walking callbacks, fs-verity APIs, compression helpers, and LRU cache APIs.
- Full-send runtime signals include a valid stream header, initial `SUBVOL`, create commands for all inode types, data writes or update-extents, xattrs, metadata updates, directory utimes, and final `END`.
- Incremental-send signals include correct `SNAPSHOT` metadata, rename/link/unlink/rmdir ordering, hard-link preservation, deletion of overwritten refs, delayed directory moves, and reused inode generation handling.
- Protocol tests should cover default version 1 behavior, explicit version selection, `BTRFS_SEND_FLAG_COMPRESSED` requiring protocol v2 or later, omitted header/end flags, fallocate hole punching, file attributes, encoded writes, and fs-verity enablement for protocol v3.
- Race-oriented tests should cover read-only enforcement, dead roots, dedupe-in-progress rejection, delalloc flush before send, commit-root update after orphan cleanup, concurrent relocation restart/fallback, and clone source validation.
- Error paths are observable through returns such as `-EPERM`, `-EAGAIN`, `-EINVAL`, `-EPROTO`, `-EBADF`, `-ENOMEM`, `-EOVERFLOW`, `-EIO`, `-ENOENT`, `-EUCLEAN`, and internal `WARN_ON`/`ASSERT` checks.
