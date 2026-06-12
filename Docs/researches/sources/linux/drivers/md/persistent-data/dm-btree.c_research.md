# Research: sources/linux/drivers/md/persistent-data/dm-btree.c

## Purpose
This file implements the main persistent B+tree operations: empty tree creation, whole-tree deletion, lookup, lookup-next, insert/overwrite, lowest/highest key search, walk, and cursors.

## Important APIs/data structures
It uses `btree_node`, `node_header`, `ro_spine`, `shadow_spine`, and `dm_btree_value_type`. Public exports include `dm_btree_empty`, `dm_btree_del`, `dm_btree_lookup`, `dm_btree_lookup_next`, `dm_btree_insert`, `dm_btree_insert_notify`, key finders, `dm_btree_walk`, and cursor APIs.

## Control flow
Creation allocates a leaf root. Lookup descends with read spines and lower/upper-bound searches. Insert descends with shadow spines, preemptively rebalances or splits full nodes, patches parent block references after shadowing, and either inserts a new key or overwrites an existing value. Whole-tree delete uses an explicit heap stack to avoid kernel stack recursion.

## Dependencies
It depends on `dm-btree-internal.h`, `dm-space-map.h`, and `dm-transaction-manager.h`.

## Integration points
Arrays and space maps use btrees as their persistent index structures. The removal implementation supplies the public remove calls declared with this API.

## Risks
Multi-level btrees rely on correct `levels` and value type selection. Insert splitting/rebalancing must preserve sorted keys and reference counts. `dm_btree_walk` is recursive and restricted to single-level trees.

## Test/build signals
Tests should cover empty roots, exact/next lookups, overwrite vs insert notification, monotonically increasing inserts, random inserts, cursor traversal, lowest/highest keys, and whole-tree deletion with value callbacks.
