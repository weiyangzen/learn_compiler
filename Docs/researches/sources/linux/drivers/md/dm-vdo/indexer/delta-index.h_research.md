# Research: sources/linux/drivers/md/dm-vdo/indexer/delta-index.h

## Purpose
`delta-index.h` declares the delta-index storage model, iterator/result object, statistics, save metadata, and public API used by the UDS indexer.

## Important APIs/Data Structures
- `struct delta_list` stores bit start, bit size, and saved search cursor for one sorted delta list.
- `struct delta_zone` owns list memory, list headers, rebalance state, coding parameters, counters, list range, and tag.
- `struct delta_list_save_info` is the packed per-list save payload header.
- `struct delta_index` groups zones and global list/load/mutability metadata.
- `struct delta_index_page` adapts one immutable page buffer into a one-zone delta index.
- `struct delta_index_entry` is both iterator state and found/insertion-point handle.
- `struct delta_index_stats` aggregates memory/rebalance/record/collision/discard/overflow/list counters.

## Control Flow
The API requires callers to initialize a mutable index or page-backed immutable index, start searches before iteration, use the returned `delta_index_entry` for value access or mutation, and finish by freeing mutable indexes. Save and restore are split into start/finish phases so callers can coordinate multiple buffered streams.

## Dependencies
It includes Linux cache alignment and local numeric/time, configuration, and IO-factory declarations. It depends on `MAX_ZONES` from configuration and record-name sizes from the indexer dependency chain.

## Integration Points
Chapter indexes and volume indexes use this API as their compact key-value substrate. Geometry uses the sizing/page-count helpers. Configured zone counts determine how mutable delta lists are distributed and saved/restored.

## Risks
- `delta_index_entry` has public and private fields in one struct; callers must not modify private fields.
- `offset` and `size` fields are 16-bit bit counts, so a single list cannot exceed the implementation limit.
- The mutable/immutable distinction is runtime state; mutation APIs must reject entries backed by immutable page buffers.
- Save/load arrays are sized by `MAX_ZONES`, so zone-count changes must stay coordinated.

## Test/Build Signals
Build signals include type-size consistency for packed save info and cache alignment of zones. Tests should exercise API sequencing errors, immutable mutation rejection, stats aggregation, and save/restore state transitions.
