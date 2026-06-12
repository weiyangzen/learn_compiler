# Research: sources/linux/drivers/md/persistent-data/dm-btree.h

## Purpose
This header declares the public persistent btree API. The btree stores 64-bit keys and arbitrary fixed-size values, supports nested btrees through `levels`, and follows immutable-root update semantics.

## Important APIs/data structures
`struct dm_btree_value_type` defines value size and optional `inc`, `dec`, and `equal` callbacks. `struct dm_btree_info` binds a transaction manager, level count, and value type. Cursor support uses `DM_BTREE_CURSOR_MAX_DEPTH`, `struct cursor_node`, and `struct dm_btree_cursor`.

## Control flow
Callers create an empty root, then perform lookups, inserts, removals, range leaf removals, key discovery, walks, or cursor iteration. Mutating operations return a new root. Disk-endian annotations mark values written to or read from metadata.

## Dependencies
The header depends on `dm-block-manager.h` and forward-declares `dm_transaction_manager`.

## Integration points
This is the central container API used by arrays and space maps. Internal btree files include it for common public definitions.

## Risks
Value callbacks are critical for reference-counted values. `levels` describes nested btrees, not normal tree depth, and misuse changes traversal behavior. Walk and cursor APIs are documented for single-level trees only.

## Test/build signals
Compilation should validate all public prototypes against implementation exports. Behavioral tests should check callback invocation, immutable roots, `-ENODATA` on misses, cursor depth limits, and endian annotation warnings.
