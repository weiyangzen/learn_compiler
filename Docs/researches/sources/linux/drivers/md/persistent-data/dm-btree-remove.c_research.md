# Research: sources/linux/drivers/md/persistent-data/dm-btree-remove.c

## Purpose
This file implements deletion from persistent btrees, including single-key removal and contiguous leaf-range removal. It preserves btree occupancy invariants while respecting copy-on-write shadowing and limited lock depth.

## Important APIs/data structures
Private helpers include `node_shift`, `node_copy`, `delete_at`, `merge_threshold`, and `struct child`. Exported APIs are `dm_btree_remove` and `dm_btree_remove_leaves`. The code uses `shadow_spine`, `btree_node`, `dm_btree_value_type`, and the shared `btree_node_validator`.

## Control flow
Deletion shadows nodes while descending. Before stepping into a child with too few entries, it rebalances with siblings, merges two nodes, merges/rebalances three nodes, or collapses a single-child root. At the leaf, it calls value `dec` callbacks and deletes the key. Range removal repeatedly removes the nearest qualifying leaf key until the end key is reached.

## Dependencies
It depends on `dm-btree.h`, `dm-btree-internal.h`, and `dm-transaction-manager.h`.

## Integration points
The btree core exposes these functions through the public header. Space-map code uses removal to delete overflow refcount entries.

## Risks
Deletion is complex and sensitive to node entry counts, sibling selection, parent key updates, and block refcounts. Errors can leave locks held if not routed through spine cleanup. Range removal mutates the input key array's final key.

## Test/build signals
Tests should cover deleting absent keys, first/last keys, root collapse, two- and three-sibling rebalancing, value `dec` callbacks, and `dm_btree_remove_leaves` ranges across node boundaries.
