# Research: sources/linux/drivers/md/dm-cache-metadata.h

## Purpose
`dm-cache-metadata.h` declares the public persistent-metadata interface for dm-cache. It exposes metadata-device limits, feature support masks, the opaque metadata handle, mapping/discard load callback types, statistics, transaction, hint, and health APIs.

## Important APIs and Data Structures
The header defines `DM_CACHE_METADATA_BLOCK_SIZE`, maximum metadata-device sector constants, feature compatibility masks, opaque `struct dm_cache_metadata`, `load_discard_fn`, `load_mapping_fn`, and `struct dm_cache_statistics`. The main API covers opening/closing metadata, resizing cache and discard bitsets, loading and setting discards, inserting/removing/loading mappings, setting dirty bits, getting/setting stats, committing, querying metadata free/device size, writing policy hints, setting read-only/read-write mode, marking and querying needs-check, aborting a transaction, and checking whether metadata was cleanly opened.

## Control Flow
Callers open or create a metadata handle with a data block size, format permission, policy hint size, and metadata version. They then resize structures, load existing mappings/discards into the target and policy, mutate mappings and dirty/discard state during operation, optionally write hints, and call `dm_cache_commit` to persist a transaction with a clean-shutdown indicator. On errors, callers can mark needs-check, switch read-only, or abort.

## Dependencies
The header depends on `dm-cache-block-types.h`, `dm-cache-policy-internal.h`, and `persistent-data/dm-space-map-metadata.h`. It exposes `struct dm_cache_policy` in signatures for mapping load and hint write integration.

## Integration Points
This is the contract between the dm-cache target, the cache policy layer, and the persistent-data implementation in `dm-cache-metadata.c`. The target supplies callbacks to rebuild in-memory mappings, and policies supply hints and identity data.

## Risks
The API assumes callers respect typed block spaces (`dm_cblock_t`, `dm_oblock_t`, `dm_dblock_t`) and transaction ordering. `dm_cache_metadata_open` can format a device if permitted, so callers must pass `may_format_device` carefully. Dirty-bit and clean-shutdown semantics must be coordinated with target suspend/resume and crash recovery.

## Test and Build Signals
Build signals include all declared functions resolving from `dm-cache-metadata.c` and correct inclusion of policy/internal types. Tests should exercise the API as a lifecycle: open, resize, mutate, load, commit, close, reopen, verify stats/hints/discards/mappings, and validate error paths for read-only or needs-check metadata.
