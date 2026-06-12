# Research: sources/linux/drivers/md/dm-clone-metadata.h

## Purpose

This header defines the public metadata contract used by the Device Mapper `clone` target. It hides `struct dm_clone_metadata` internals while exposing metadata geometry constants, open/close functions, hydration bitmap queries and updates, transaction commit operations, failure recovery helpers, and metadata space accounting.

## Important APIs/Data Structures

- `struct dm_clone_metadata` is forward-declared as an opaque metadata handle owned by `dm-clone-metadata.c`.
- `DM_CLONE_METADATA_BLOCK_SIZE`, `DM_CLONE_METADATA_MAX_SECTORS`, `DM_CLONE_METADATA_MAX_SECTORS_WARNING`, and `SPACE_MAP_ROOT_SIZE` define metadata-device sizing and on-disk root layout constraints.
- `dm_clone_metadata_open()` opens existing metadata or formats an all-zero metadata device using the provided target size and region size. `dm_clone_metadata_close()` releases the metadata context.
- `dm_clone_set_region_hydrated()` and `dm_clone_cond_set_range()` update the current transaction's in-core hydrated-region state.
- `dm_clone_metadata_pre_commit()` and `dm_clone_metadata_commit()` define the two-phase commit interface used to separate transaction capture from final durable metadata commit.
- `dm_clone_metadata_abort()`, `dm_clone_reload_in_core_bitset()`, `dm_clone_metadata_set_read_only()`, and `dm_clone_metadata_set_read_write()` support failure handling and rollback.
- Query helpers report hydration completion, per-region state, range state, hydrated count, next unhydrated region, free metadata blocks, and total metadata blocks.

## Control Flow

- A clone target first calls `dm_clone_metadata_open()` with its metadata block device, logical target size, and fixed region size.
- During I/O, the target calls the hydration query helpers to decide whether reads and writes should go to the source or destination device.
- When hydration, overwrite, or discard handling makes a region durable on the destination, the target calls `dm_clone_set_region_hydrated()` or `dm_clone_cond_set_range()` to record the change in the current transaction.
- To commit safely, the target calls `dm_clone_metadata_pre_commit()`, flushes the destination data device, then calls `dm_clone_metadata_commit()`. Updates after pre-commit belong to the next transaction.
- On metadata errors, the target can set read-only mode, abort the transaction, and reload the in-core bitset from disk before continuing in a degraded mode.
- On teardown, `dm_clone_metadata_close()` releases persistent-data and in-memory bitmap resources.

## Dependencies

- Includes persistent-data block manager and metadata space-map headers for `dm_block_t`, metadata block sizing, and max-sector constants.
- Uses kernel `sector_t`, block-device, and boolean types provided by the surrounding kernel include environment.
- The implementation depends on `dm-clone-metadata.c`; this header is the target-facing API boundary rather than a standalone metadata implementation.

## Integration Points

- `dm-clone-target.c` is the primary consumer and relies on the comments here for context constraints: some updates are nonblocking and interrupt-context safe, while range updates and bitmap reload have stricter calling rules.
- The two-phase commit description is central to clone target crash consistency because it requires destination-device flushing between `pre_commit` and `commit`.
- Metadata limits are consumed by target constructor validation and warnings for oversized metadata devices.
- Status output integrates through the hydrated-region counters and metadata block count helpers.

## Risks

- The API exposes concurrency requirements in comments rather than in types. Callers must preserve the documented interrupt-context and read-only sequencing rules.
- `dm_clone_metadata_pre_commit()` changes transaction ownership for future region updates; callers that forget the required data-device flush before `commit()` can persist metadata for data that is not durable.
- Existing metadata binds target size and region size. Callers must not vary those parameters for the same metadata device.
- Range hydration uses `start + nr_regions` arithmetic and depends on implementation-side overflow checks; callers should still avoid untrusted or unbounded region ranges.

## Test/Build Signals

- Build signal: consumers should include this header and link against `dm-clone-metadata.c` without needing access to private metadata structs.
- Constructor signal: metadata open should succeed for a new all-zero metadata device and for an existing device with matching target and region sizes.
- Runtime signal: region query helpers should change after set/range update calls, while metadata block count helpers should support target status output.
- Commit signal: a test that calls pre-commit, flushes destination data, then commits should survive reopen with the hydrated bits preserved.
- Failure signal: after read-only mode, update, commit, and abort APIs are expected to reject writes as documented.
