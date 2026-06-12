# Research: sources/linux/drivers/md/bcache/bset.c

## Purpose
This file implements bcache key-list handling, key trimming/copying, auxiliary search trees for bsets, btree-key allocation/init, insertion, lookup, iteration, sorting, and debug checking for keys inside btree nodes.

## Important APIs/Data Structures
Important APIs include `bch_btree_keys_alloc()`, `bch_btree_keys_free()`, `bch_btree_keys_init()`, `bch_bset_init_next()`, `bch_bset_build_written_tree()`, `bch_bset_fix_invalidated_key()`, `bch_bkey_try_merge()`, `bch_bset_insert()`, `bch_btree_insert_key()`, `__bch_bset_search()`, `bch_btree_iter_push()`, `bch_btree_iter_stack_init()`, `bch_btree_iter_next()`, sorting entry points, and `bch_btree_keys_stats()`. Internal structures include packed `struct bkey_float` and `struct bset_search_iter`.

## Control Flow
Allocation reserves memory for raw btree keys, bkey-float search trees, and previous-key offset tables. New bsets start as unwritten with a simple lookup table. Written bsets build an auxiliary binary search tree, where each tree node indexes a cacheline range and stores compressed key comparison data. Inserts search the merged btree view, allow caller fixups, try back/front merges, and otherwise insert into the current unwritten set. Lookups choose linear scan, write-set table search, or written-set tree search, then finish with a linear scan. Sorting merges all bsets through a heap iterator and rebuilds the written tree.

## Dependencies
The file depends on `util.h`, `bset.h`, console locking for debug dumps, scheduler clock timing, random sequence generation, prefetching, mempools, heap helpers, and bcache-specific key operations supplied through `struct btree_keys_ops`.

## Integration Points
Btree code uses this file to maintain the in-memory representation of each btree node. Extent code supplies invalid/bad/merge/fixup callbacks. Journal replay and btree updates insert keys through these helpers, while GC and rewrite paths sort/filter stale keys.

## Risks
The auxiliary tree logic is highly sensitive to pointer arithmetic, cacheline indexing, and variable-length keys. Sorting can allocate high-order pages and falls back to a mempool. The local source contains suspicious extra braces in `bch_bset_fix_invalidated_key()` and other malformed fragments, which are direct build risks if present in the compiled tree.

## Test/Build Signals
Compile with `CONFIG_BCACHE` and optionally `CONFIG_BCACHE_DEBUG`. Runtime validation should cover insert/merge behavior, overlap trimming, lookup correctness across written and unwritten bsets, sort/lazy-sort paths, stale-key filtering, and expensive debug checks catching ordering errors.
