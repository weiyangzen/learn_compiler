# Research: sources/linux/fs/btrfs/tree-mod-log.c

## Purpose

`tree-mod-log.c` implements Btrfs' tree modification log. The log gives readers a historical, sequence-numbered view of internal tree blocks while concurrent operations mutate roots, move keys, replace keys, or free extent buffers. This is used when code needs a consistent old tree view, especially around backreference and extent walking while subvolume trees or the extent tree are changing.

The implementation records enough inverse operations to rewind an internal extent buffer to a requested sequence. It deliberately skips leaves and skips tree owners outside the extent tree and filesystem trees because those are the trees needed by the consistency use case.

## Important APIs and Data Structures

- `struct tree_mod_elem` is the private rb-tree record. It stores the affected logical address, log sequence, operation type, slot, generation, and a union for slot changes, move operations, or root replacement metadata.
- `struct tree_mod_root` stores the previous root logical address and level for `BTRFS_MOD_LOG_ROOT_REPLACE`.
- `btrfs_get_tree_mod_seq()` registers a tree-mod-log user in `fs_info->tree_mod_seq_list`, assigns a fresh sequence, and sets `BTRFS_FS_TREE_MOD_LOG_USERS`.
- `btrfs_put_tree_mod_seq()` unregisters a user and frees log entries older than the lowest remaining user sequence.
- `btrfs_tree_mod_log_insert_key()`, `btrfs_tree_mod_log_insert_move()`, `btrfs_tree_mod_log_eb_copy()`, `btrfs_tree_mod_log_free_eb()`, and `btrfs_tree_mod_log_insert_root()` record specific btree mutations.
- `btrfs_tree_mod_log_rewind()` rewinds a read-locked internal extent buffer to `time_seq`.
- `btrfs_get_old_root()` and `btrfs_old_root_level()` reconstruct or inspect an older root view.
- `btrfs_tree_mod_log_lowest_seq()` exposes the oldest active blocker sequence.

The log itself is `fs_info->tree_mod_log`, an rb-tree keyed by logical address and sequence. `fs_info->tree_mod_log_lock` serializes readers, insertions, blocker list changes, and cleanup.

## Control Flow

Readers call `btrfs_get_tree_mod_seq()` before operations that need a stable historical view. This increments `fs_info->tree_mod_seq`, links the caller's `btrfs_seq_list`, and leaves a blocker that prevents cleanup of newer-enough log records.

Writers first check `tree_mod_need_log()`. If no users exist, or the extent buffer owner/level is not relevant, the mutation path returns quickly. If logging might be needed, the code allocates the required `tree_mod_elem` records before taking `tree_mod_log_lock`; then `tree_mod_dont_log()` rechecks under the write lock so allocation failures are ignored when logging became unnecessary.

Insertion paths record operations in reverse-replayable form. Key insert/replace/remove snapshots the existing key pointer and generation. Moves record `src_slot`, `dst_slot`, and item count, plus removal records for overwritten slots when moving toward the front. Extent-buffer copies log destination movement, source removals, destination additions, and source movement. Root replacement optionally logs removal of the old root's children, then logs the old root metadata under the new root logical address.

Historical lookup uses `tree_mod_log_search()` for the newest record at or after a sequence and `tree_mod_log_search_oldest()` for root ancestry walking. `tree_mod_log_oldest_root()` follows root replacement records from the current root back to the oldest root relevant to `time_seq`.

Rewind starts from a cloned or dummy extent buffer. `tree_mod_log_rewind()` walks log records for the same logical address while `tm->seq >= time_seq` and applies the inverse of each operation: removed keys are restored, replaced keys are restored, added keys decrement item count, moves are undone with `memmove_extent_buffer()`, and root replacement records are ignored except when root setup already handled them.

Cleanup happens in `btrfs_put_tree_mod_seq()`. If the removed blocker was the oldest, entries with sequence numbers lower than the next oldest blocker are erased and freed. If no blockers remain, the users flag is cleared.

## Dependencies

The file includes `messages.h`, `tree-mod-log.h`, `disk-io.h`, `fs.h`, `accessors.h`, and `tree-checker.h`. It depends on Btrfs extent-buffer accessors for node keys, block pointers, generations, headers, owners, levels, and item counts. It also uses root reading and locking helpers, dummy/clone extent-buffer allocation, tree block parent checks, rb-trees, kernel lists, atomics, bit flags, rwlocks, `GFP_NOFS` allocation, and Btrfs warning/assertion helpers.

## Integration Points

- Btree mutation paths call the insert helpers before modifying internal nodes, moving keys, copying between extent buffers, freeing nodes, or replacing roots.
- Backreference and extent-walking code can use `btrfs_get_tree_mod_seq()` and later pass the sequence to old-root or rewind helpers.
- Root management integrates through `btrfs_get_old_root()` and `btrfs_old_root_level()`, which reconstruct root buffers across root replacement history.
- Filesystem state integration uses `fs_info->tree_mod_seq`, `tree_mod_seq_list`, `tree_mod_log`, `tree_mod_log_lock`, and `BTRFS_FS_TREE_MOD_LOG_USERS`.
- Disk IO integration appears when old roots must be read from disk with `read_tree_block()` rather than built from a dummy or clone.

## Risks

- Sequence ordering and rb-tree ordering are central. A wrong comparison or cleanup threshold could drop records still needed by an active reader.
- Logging decisions are intentionally double-checked around allocation and locking. Changing this pattern can turn avoidable allocation failures into mutation failures or miss required log records.
- Rewind correctness depends on logging operations in an order that can be inverted. Moves and copies are especially sensitive because intermediate slot validity can differ from final `nritems`.
- `tree_mod_log_rewind()` contains `BUG_ON`, `ASSERT`, and `WARN_ON` checks; malformed log records or inconsistent starting buffers can produce kernel warnings or fatal assertions.
- Root replacement is special because the log key is the new root logical address while the data points to the old root. Misusing normal block rewind logic for roots would reconstruct the wrong tree.
- The implementation assumes caller-provided locking around extent buffers and root nodes; returning cloned buffers changes ownership and lock state.

## Test/Build Signals

- Build coverage should include Btrfs with tree modification logging callers enabled and common debug/assert configurations.
- Runtime signals include warnings about invalid move slots, failed old root tree block reads, excessive rewound `nritems`, and assertion failures in rewind paths.
- Functional coverage should exercise key add/remove/replace, moves in both directions, extent-buffer copy, freeing internal nodes, root replacement with and without old-root removal logging, and cleanup when multiple sequence blockers overlap.
- Concurrency tests should hold a tree-mod sequence while another thread mutates subvolume or extent trees, then verify old-root and rewound-node traversal remains consistent.
- Negative-path coverage should include allocation failures before locking, disappearing log users between allocation and insertion, and stale old-root disk reads.
