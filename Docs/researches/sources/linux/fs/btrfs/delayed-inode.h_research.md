# Research: sources/linux/fs/btrfs/delayed-inode.h

## Purpose
This header defines the delayed inode and delayed directory item interface for Btrfs. It exposes the core delayed-node and delayed-item data structures, constants, and callable APIs used by directory, inode, logging, transaction, and cleanup code.

## Important APIs and Data Structures
`enum btrfs_delayed_item_type` distinguishes insertion and deletion items. `struct btrfs_delayed_node` stores the inode id, root pointer, insertion/deletion rbtrees, queued lists, inode item snapshot, counters, flags, reservation fields, and optional reference trackers. `struct btrfs_delayed_item` stores a dir-index offset, list links for flushing/readdir/logging, data payload, type, reservation bytes, and refcount. The public APIs cover delayed root initialization, dir-index insert/delete, delayed item draining, inode update/fill, readdir integration, log integration, eviction cleanup, root cleanup, and debug assertions.

## Control Flow
Users obtain or create delayed nodes through the implementation, add delayed dir-index or inode updates through exported functions, and later flush them through transaction commit or explicit per-inode commit calls. Readdir and logging helpers take references to pending items on temporary lists and must release them with the matching put helpers.

## Dependencies
The header depends on Linux rbtrees, lists, mutexes, waitqueues, atomics, refcounts, file-system types, optional ref tracker support, and Btrfs `ctree.h` definitions for `struct btrfs_inode_item` and delayed root state.

## Integration Points
`dir-item.c` calls `btrfs_insert_delayed_dir_index()` for the secondary directory index. Inode lifecycle code uses the delayed node removal and kill APIs. Transaction code runs delayed items before committing, and tree logging/readdir code uses the list-based delayed item accessors to merge pending directory state with committed btree state.

## Risks
Because this header exposes internal structures, callers can accidentally rely on fields that are protected by `btrfs_delayed_node::mutex` or delayed-root locks. The item list links are role-specific, so using readdir or log helpers without the matching put helper can leak references. Debug ref tracking compiles to no-op wrappers when disabled, so correctness must not depend on tracker side effects.

## Test and Build Signals
Build signals include compile failures if delayed node fields or helper signatures drift from users in directory, inode, and logging code. Runtime signals include delayed-root empty assertions, successful directory logging with pending delayed items, and no use-after-free or refcount warnings under debug kernels.
