# Research: sources/linux/fs/btrfs/block-group.h

## Purpose

`block-group.h` declares the in-memory block group model and the public APIs used by Btrfs allocation, transactions, free-space management, discard, relocation, zoned mode, and mount/unmount code. It is the contract implemented primarily by `block-group.c`.

The header defines block group runtime states, chunk allocation force modes, free-space caching state, discard state, block group size classes, the `struct btrfs_caching_control` worker context, and the central `struct btrfs_block_group`.

## Important APIs and Data Structures

- `enum btrfs_disk_cache_state` tracks v1 free-space cache persistence: written, error, clear, or setup.
- `enum btrfs_block_group_size_class` groups data-only allocation sizes into none, small, medium, and large classes.
- `enum btrfs_discard_state` describes async discard passes over extent and bitmap free-space entries plus reset/fully-remapped states.
- `enum btrfs_chunk_alloc_enum` controls chunk allocation pressure: no force, limited, force, and force-for-extent.
- `enum btrfs_block_group_flags` defines runtime-only flags such as inserted chunk item, removed, new, needs free-space-tree insertion, sequential zone, fully remapped, and stripe removal pending.
- `enum btrfs_caching_type` tracks free-space cache progress: no cache, started, finished, or error.
- `struct btrfs_caching_control` carries async caching worker state: list linkage, mutex, wait queue, work item, block group pointer, progress counter, and refcount.
- `struct btrfs_block_group` is the main object. Key fields include:
  - Identity and range: `fs_info`, optional free-space inode, `start`, `length`, `flags`, `global_root_id`.
  - Accounting: `pinned`, `reserved`, `used`, `delalloc_bytes`, `bytes_super`, remap bytes, identity remap count, and last-committed snapshots.
  - Free-space and cache state: thresholds, `cached`, `caching_ctl`, `free_space_ctl`, disk cache state, free-space tree bitmap booleans.
  - Allocation/listing: `space_info`, rb-tree node, raid-profile list, cluster list, unused/reclaim/deleted/new list node, read-only list.
  - Synchronization/lifetime: spinlock, data rwsem, refcount, reservation and nocow atomics, frozen counter, free-space mutex.
  - Discard and dirty writeback: discard list/index/cursor/state, dirty list, io list, `btrfs_io_ctl`.
  - Zoned state: allocation offset, zone unusable/capacity, metadata write pointer, physical map, active list, finish work, last extent buffer.
  - Optimization state: `size_class`, `reclaim_mark`.

Important inline helpers include `btrfs_block_group_end()`, `btrfs_is_block_group_used()`, `btrfs_is_block_group_data_only()`, `btrfs_block_group_available_space()`, allocation profile wrappers, and `btrfs_block_group_done()`.

## Control Flow

The header’s declarations expose a lifecycle. Mount code calls `btrfs_read_block_groups()` to create and register block group objects. Allocation code locates groups through lookup helpers, reserves bytes with `btrfs_add_reserved_bytes()`, commits allocations or frees with `btrfs_update_block_group()`, and may request chunks through `btrfs_chunk_alloc()` or `btrfs_force_chunk_alloc()`.

Free-space discovery flows through `btrfs_cache_block_group()`, `btrfs_get_caching_control()`, `btrfs_wait_block_group_cache_progress()`, and `btrfs_add_new_free_space()`. Dirty block group persistence is exposed through `btrfs_setup_space_cache()`, `btrfs_start_dirty_block_groups()`, and `btrfs_write_dirty_block_groups()`.

Deletion and reclaim flow through `btrfs_mark_bg_unused()`, `btrfs_delete_unused_bgs()`, `btrfs_mark_bg_to_reclaim()`, `btrfs_reclaim_bgs()`, `btrfs_reclaim_block_groups()`, `btrfs_start_trans_remove_block_group()`, and `btrfs_remove_block_group()`.

Read-only/freeze/swap extent APIs protect special users: `btrfs_inc_block_group_ro()`, `btrfs_dec_block_group_ro()`, NOCOW writer tracking, reservation waits, freeze/unfreeze, and swap extent counters.

## Dependencies

The header includes Linux synchronization and container primitives, UAPI tree definitions, and `free-space-cache.h`. It forward-declares Btrfs core types such as chunk maps, filesystem info, inodes, and transactions to keep the API usable across subsystems without pulling in full definitions.

Its declared functions depend on implementation files for space-info accounting, transactions, extent-tree updates, volumes/chunk maps, discard, zoned mode, and free-space-cache/tree behavior.

## Integration Points

- Allocation and extent-tree code use reservation, size-class, chunk allocation, and accounting APIs.
- Transaction code uses pending block group creation and dirty block group writeback APIs.
- Mount/unmount code uses read, cache cleanup, and free APIs.
- Free-space-cache and free-space-tree code use cache state, `free_space_ctl`, and free-space insertion APIs.
- Relocation, scrub, discard, balance, and zoned code use read-only, frozen, reclaim, fully-remapped, and discard state fields.
- `btrfs_inode` indirectly embeds reservation behavior because inode metadata updates use block reserves while extent allocation maps into block groups.

## Risks

- Many fields require specific locks. Inline helpers such as `btrfs_is_block_group_used()` and `btrfs_block_group_available_space()` assert `bg->lock`; callers that bypass the lock can read inconsistent accounting.
- `bg_list` is intentionally reused for several lists. Incorrect list ownership or refcount handling can leak block groups or double-remove entries.
- Runtime flags are not on-disk flags. Confusing them with persisted block group item flags can corrupt lifecycle decisions.
- `cached` uses memory ordering through `btrfs_block_group_done()`; waiters must respect the helper rather than open-coding checks.
- Zoned fields are meaningful only for zoned filesystems, while size classes apply only to non-zoned data-only block groups.

## Test/Build Signals

- Header consumers should compile with `CONFIG_BTRFS_DEBUG` both enabled and disabled because `btrfs_should_fragment_free_space()` is conditionally declared.
- Build errors around incomplete types usually indicate a source file needs a concrete subsystem header rather than expanding this header.
- Lockdep should catch misuse of locked helpers for used/available counters.
- Runtime assertions around list emptiness, refcounts, swap extents, and cache state in `block-group.c` are the practical signals that callers are respecting this API contract.
