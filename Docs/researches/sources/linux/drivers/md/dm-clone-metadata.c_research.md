# Research: sources/linux/drivers/md/dm-clone-metadata.c

## Purpose

This file implements persistent metadata for the Device Mapper `clone` target. It stores and loads the on-disk bitmap that records which destination regions are hydrated, maintains an in-core region bitmap for fast I/O decisions, batches region state changes in dirty maps, and provides the two-phase commit protocol used by the clone target to make metadata durable only after copied destination data has been flushed.

## Important APIs/Data Structures

- `struct superblock_disk` is the packed on-disk superblock. It contains checksum fields, magic/version, metadata space-map root, target size, region size, and the disk-bitset root.
- `struct dm_clone_metadata` is the private metadata context. It owns the metadata block device, target and region geometry, region count, in-core `region_map`, two dirty maps, bitmap spinlock, read-only/fail state, block manager, transaction manager, space map, disk bitset info, superblock root buffers, and hydration completion flag.
- `struct dirty_map` contains `dirty_regions`, `dirty_words`, and `changed`. Two instances are swapped at pre-commit time so new metadata updates can proceed while the previous transaction is being flushed.
- Public APIs include `dm_clone_metadata_open/close`, `dm_clone_set_region_hydrated`, `dm_clone_cond_set_range`, `dm_clone_metadata_pre_commit`, `dm_clone_metadata_commit`, `dm_clone_metadata_abort`, read-only/read-write mode setters, in-core bitmap reload, hydration query helpers, and metadata space counters.
- The superblock validator checks magic, checksum, location, and supported metadata version before metadata is opened.

## Control Flow

- `dm_clone_metadata_open()` allocates the metadata context, computes `nr_regions` and `nr_words`, allocates the in-core region bitmap, opens or formats persistent structures, loads the on-disk bitset into memory, initializes dirty maps, and marks hydration complete if every region bit is set.
- Opening existing metadata reads and validates the superblock, checks that target size and region size match the current table, opens the transaction manager with the stored space-map root, initializes disk-bitset access, and records the bitset root.
- Formatting creates a transaction manager and space map, creates an empty disk bitset resized to the region count, pre-commits metadata blocks, writes the space-map root and geometry to the superblock, and commits the superblock.
- `dm_clone_set_region_hydrated()` and `dm_clone_cond_set_range()` update the in-core region map plus the active dirty map under `bitmap_lock`. These paths avoid blocking I/O and defer persistent bitset updates until commit.
- `dm_clone_metadata_pre_commit()` takes the metadata write semaphore, rejects fail/read-only state, swaps `current_dmap` to the clean dirty map, and records the previous dirty map as `committing_dmap`.
- `dm_clone_metadata_commit()` flushes `committing_dmap`: for each dirty word it sets the corresponding bits in the persistent dm-bitset, flushes the bitset, pre-commits transaction metadata, copies the space-map root, writes the superblock, commits it, clears the dirty map changed flag, and updates `hydration_done` if the whole region map is set.
- `dm_clone_metadata_abort()` destroys and recreates persistent structures from the last committed transaction; if reopen fails, it marks metadata as failed so future operations refuse I/O.

## Dependencies

- Persistent-data infrastructure: `dm-block-manager`, `dm-transaction-manager`, `dm-space-map-metadata`, `dm-bitset`, block validators, and metadata space-map root handling.
- Linux bitmap APIs for in-memory region tracking, including `bitmap_full`, `bitmap_weight`, `find_next_zero_bit`, `find_next_bit`, and bit operations under spinlocks.
- Kernel synchronization primitives: `rw_semaphore` for blocking metadata operations and `spin_lock_irq*` for nonblocking bitmap updates.
- Block-device metadata geometry constants from `dm-clone-metadata.h`, including metadata block size and space-map root size.

## Integration Points

- `dm-clone-target.c` calls hydration query helpers in the fast map path, calls `dm_clone_set_region_hydrated()` when a region copy or overwrite completes, calls `dm_clone_cond_set_range()` to make discarded regions hydrated, and uses the pre-commit/flush/commit sequence for crash consistency.
- The two-phase commit API intentionally separates metadata update capture from durable commit so the target can flush the destination device after `pre_commit()` and before committing the bitmap.
- Read-only mode is coordinated with the target's metadata failure handling. After setting read-only, the target may safely call `dm_clone_reload_in_core_bitset()` to discard uncommitted in-core state.
- Status reporting in the target consumes `dm_clone_nr_of_hydrated_regions`, metadata block counters, and `dm_clone_is_hydration_done()`.

## Risks

- `dm_clone_reload_in_core_bitset()` performs I/O and intentionally does not take `bitmap_lock`; it is only safe after metadata is made read-only or when no concurrent bitmap update can occur.
- Dirty-map swapping assumes the next map is clean and no commit is already active. Failed commits leave state that prevents blindly starting another transaction.
- The nonblocking region update functions modify in-core state before disk commit. Crash consistency relies on the target flushing destination data between `pre_commit()` and `commit()`.
- `dm_clone_cond_set_range()` must not be called from interrupt-disabled contexts because it uses `spin_lock_irq()`, while `dm_clone_set_region_hydrated()` uses irqsave and is documented as interrupt-context safe.
- Metadata geometry is immutable once formatted. Target size or region size mismatches cause open failure, so table reloads must preserve these values for existing metadata.
- If abort cannot reopen persistent data structures, the metadata object enters fail state and later close skips normal persistent destruction.

## Test/Build Signals

- Build signal: this file must compile with the persistent-data APIs and exported function declarations in `dm-clone-metadata.h`.
- Fresh-device signal: opening all-zero metadata should format a valid superblock and an empty bitset sized to `nr_regions`.
- Existing-device signal: reopening should validate checksum, magic, version, target size, region size, space-map root, and bitset root, then reconstruct the in-core bitmap.
- Commit signal: setting regions hydrated should make `dm_clone_changed_this_transaction()` true, `pre_commit()` should swap dirty maps, and `commit()` should persist only dirty words.
- Failure signal: read-only mode should make update and commit APIs return `-EPERM`; abort/reload paths should restore the in-core bitmap from the last committed on-disk state.
