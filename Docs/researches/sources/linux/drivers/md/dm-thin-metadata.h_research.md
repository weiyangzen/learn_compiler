# Research: sources/linux/drivers/md/dm-thin-metadata.h

## Purpose

This header defines the public metadata API used by the thin provisioning target. It exposes opaque handles for pool metadata and thin devices, declares the metadata limits and feature flags, and specifies operations for thin-device lifecycle, mappings, transactions, metadata snapshots, accounting, resizing, low-space notification, and pre-commit callbacks.

## Important APIs/Data Structures

- `THIN_METADATA_BLOCK_SIZE`, `THIN_METADATA_MAX_SECTORS`, and `THIN_METADATA_MAX_SECTORS_WARNING` define metadata device sizing and warning thresholds.
- `THIN_METADATA_NEEDS_CHECK_FLAG` is the on-disk superblock flag that marks metadata as requiring userspace repair or validation.
- `struct dm_pool_metadata` and `struct dm_thin_device` are opaque types implemented by `dm-thin-metadata.c`.
- `dm_thin_id` is the 64-bit device identifier stored in metadata and accepted by target messages.
- `struct dm_thin_lookup_result` returns a data block and a `shared` bit for copy-on-write decisions.
- `dm_pool_pre_commit_fn` is the callback signature for pool target work that must run immediately before metadata commit.
- The declared API covers open/close, create thin, create snapshot, delete device, commit/abort, transaction id get/set, metadata snapshot reserve/release/get, thin open/close, mapping lookup/range lookup/insert/remove, accounting, sharing, reference count updates, resize, read-only/read-write switching, threshold registration, `needs_check`, prefetch, and pre-commit registration.

## Control Flow

- A caller opens a metadata device with `dm_pool_metadata_open()`, passing a data block size and whether formatting is allowed, then creates devices or opens existing thin devices by id.
- Runtime I/O paths use `dm_thin_find_block()` and `dm_thin_find_mapped_range()` to resolve logical thin blocks, `dm_pool_alloc_data_block()` to reserve data space, and `dm_thin_insert_block()` or `dm_thin_remove_range()` to update mappings.
- Management paths call create, snapshot, delete, transaction-id, and metadata-snapshot functions, then commit changes through `dm_pool_commit_metadata()`.
- Error recovery uses `dm_pool_abort_metadata()` to roll back uncommitted changes; callers can query `dm_thin_aborted_changes()` to learn whether a thin had changes discarded.
- Pool mode transitions call read-only/read-write helpers and use `dm_pool_metadata_set_needs_check()` when consistency requires repair before returning to write mode.

## Dependencies

- Includes persistent-data block manager, generic space map, and metadata space map headers for `dm_block_t`, `dm_sm_threshold_fn`, and related types.
- Depends on kernel `struct block_device`, `sector_t`, boolean types, and Device Mapper persistent-data conventions.
- Implemented by `dm-thin-metadata.c` and consumed primarily by `dm-thin.c`.

## Integration Points

- `dm-thin.c` relies on this API as the only direct metadata interface for thin-pool table construction, messages, worker processing, status output, suspend/resume commits, and failure handling.
- Userspace-visible pool messages map almost one-to-one onto header calls such as `dm_pool_create_thin`, `dm_pool_create_snap`, `dm_pool_delete_thin_device`, `dm_pool_set_metadata_transaction_id`, and metadata snapshot reserve/release.
- Low metadata-space events are wired through `dm_pool_register_metadata_threshold()`, while commit integration is wired through `dm_pool_register_pre_commit_callback()`.

## Risks

- The header documents important errno semantics, including `-EWOULDBLOCK` for nonblocking lookup, `-ENODATA` for missing mappings, and `-ENOSPC` for impossible data-device shrink. Callers must preserve those distinctions.
- `dm_pool_abort_metadata()` has a narrow post-failure contract: if it fails, only close remains useful. Callers that continue normal metadata operations risk cascading failures.
- Metadata snapshots are read-only views for userspace and should be released quickly; holding them causes copy-on-write overhead in metadata operations.
- The feature support masks are currently zero, so any unknown on-disk incompat or read-write-incompatible feature must block access in the implementation.

## Test/Build Signals

- Build signal: the header must be self-consistent with persistent-data type definitions and with all exported definitions in `dm-thin-metadata.c`.
- API signal: thin target compilation exercises every major declaration because `dm-thin.c` calls lifecycle, mapping, accounting, resize, threshold, pre-commit, and mode-switching APIs.
- Behavioral signal: tests should cover lookup errno cases, create/snapshot/delete messages, commit/abort behavior, metadata snapshot reserve/release, low-water threshold callbacks, and `needs_check` transitions.
