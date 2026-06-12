# Research: sources/linux/drivers/md/dm-bio-prison-v1.h

## Purpose
`dm-bio-prison-v1.h` declares the original DM bio prison API and deferred-set API. It documents how bios are detained in cells keyed by virtual or physical block ranges and how deferred work is held until outstanding entries complete.

## Important APIs/data structures
Public data structures include opaque `struct dm_bio_prison`, `struct dm_cell_key`, concrete `struct dm_bio_prison_cell`, opaque `struct dm_deferred_set`, and opaque `struct dm_deferred_entry`. `struct dm_cell_key` contains `virtual`, `dev`, `block_begin`, and `block_end`. `struct dm_bio_prison_cell` exposes `user_list`, RB tree node, key, holder bio, and detained bio list so callers can manage allocation and client lists.

Key APIs are `dm_bio_prison_create()`, `dm_bio_prison_destroy()`, cell alloc/free wrappers, `dm_cell_key_has_valid_range()`, `dm_bio_detain()`, cell release/error/visit helpers, and deferred-set create/destroy/inc/dec/add-work helpers.

## Control flow
Callers create a prison, allocate or provide a cell, construct a key, validate key range when needed, then call `dm_bio_detain()`. A return of `0` means the supplied bio is the holder and the caller owns the critical region; a return of `1` means another holder exists and the bio was detained. Later, the holder releases the cell and receives detained bios for resubmission or completion. Deferred-set callers increment an entry for active work, add later work to the set, and decrement entries to sweep ready work onto a provided list.

## Dependencies
The header depends on DM persistent-data and thin metadata types for `dm_block_t` and `dm_thin_id`, plus kernel bio and RB tree definitions.

## Integration points
The implementation is in `dm-bio-prison-v1.c`. DM thin-related targets use this API to prevent conflicting bios from racing with metadata updates or block sharing changes. The deferred-set API is used to delay work until earlier reads or shared-block users finish.

## Risks
The key range must not exceed `BIO_PRISON_MAX_RANGE` and must not cross a boundary of that size. Callers see the cell structure and can corrupt prison internals if they mutate fields other than intended client-use list state. Correct ownership of preallocated cells and returned bio lists is caller responsibility. Deferred entries must be decremented exactly once per increment to avoid permanently deferred work or premature release.

## Test/build signals
Build coverage should include users that allocate cells externally and users of the deferred-set API. Runtime signals include correct detention return values, proper bio list return on release, warnings on invalid ranges, and deferred work lists becoming ready only after relevant counts reach zero.
