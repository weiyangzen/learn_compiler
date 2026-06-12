# Research: sources/linux/fs/ubifs/lpt_commit.c

## Purpose

`lpt_commit.c` implements commit-time handling for the UBIFS LEB Properties Tree. Its job is to freeze dirty LPT cnodes, lay out their new on-flash positions, write updated pnodes/nnodes plus `ltab` and optional `lsave`, run LPT trivial garbage collection, ensure the LPT never runs out of writable space, and free obsolete in-memory nodes after the master node has made the new LPT durable.

## Important APIs/Data Structures

- `ubifs_lpt_start_commit()` is the start-commit entry point. It checks LPT space, starts trivial GC, optionally dirties more nodes, populates `lsave`, builds the commit list, lays out nodes, computes the LPT hash into the master node, and snapshots `ltab`.
- `ubifs_lpt_end_commit()` writes the frozen commit list and frees obsolete cnodes.
- `ubifs_lpt_post_commit()` completes trivial GC and runs LPT GC for big LPT while free space is low.
- `ubifs_lpt_free()` releases read/write LPT resources.
- `get_cnodes_to_commit()` creates the circular `cnext` list of dirty cnodes and marks them `COW_CNODE`.
- `layout_cnodes()` assigns new LEB/offset positions without writing.
- `write_cnodes()` replays that layout, packs nodes, clears dirty/COW flags with memory barriers, writes aligned chunks, and updates the LPT head.
- `lpt_gc()` and `lpt_gc_lnum()` reclaim LPT LEBs by dirtying live nodes in selected LPT eraseblocks.

Core state lives in `struct ubifs_cnode`, `struct ubifs_nnode`, `struct ubifs_pnode`, `struct ubifs_lpt_lprops`, `c->lpt_cnext`, dirty counts, `c->ltab`, `c->ltab_cmt`, `c->lsave`, and LPT dirty flags (`LTAB_DIRTY`, `LSAVE_DIRTY`).

## Control Flow

Start commit locks `lp_mutex`, validates debug free-space/accounting checks, performs one-time post-mount free-space repair if requested, and marks trivially garbage-collectable LPT LEBs. If there are no dirty pnodes, it exits. For small LPT, low free space forces `make_tree_dirty()` so the whole tree is rewritten. For big LPT, `populate_lsave()` records useful LEB numbers from empty/freeable/dirty/free lprops lists and heaps.

`get_cnodes_to_commit()` walks the dirty LPT tree, builds a circular list, and marks the nodes copy-on-write. `layout_cnodes()` starts at the current LPT head, places `lsave` and `ltab` opportunistically, assigns every dirty cnode a new address, advances across LPT LEBs with `alloc_lpt_leb()`, and updates `ltab` free/dirty accounting for padding and unused tail space. After layout, the LPT hash is calculated and `ltab` is copied to `ltab_cmt` for writing.

End commit calls `write_cnodes()`, which uses `realloc_lpt_leb()` to allocate the same LEB sequence selected during layout, packs each node into `c->lpt_buf`, writes aligned chunks with `ubifs_leb_write()`, updates `nhead_lnum/nhead_offs`, and clears commit flags. Obsolete COW copies are freed after the write completes. Post-commit unmaps trivially collectable LEBs and may run LPT GC repeatedly.

## Dependencies

This file includes `ubifs.h`, `<linux/crc16.h>`, `<linux/slab.h>`, and `<linux/random.h>`. It depends on `lpt.c` pack/read/lookup/hash routines, LEB I/O helpers, lprops categories/heaps/lists, commit sequencing, debug predicates, kernel bit operations, and mutex-protected lprops state.

## Integration Points

The global UBIFS commit path calls the start/end/post functions around master-node writing. `master.c` persists the locations and hash prepared here. `lpt.c` owns the serialized format and lookup tree that this file mutates. Lprops users may continue to read while COW flags protect nodes scheduled for commit. Big-LPT mount latency depends on `populate_lsave()` because `lpt.c` reads those saved LEB numbers to warm useful pnodes.

## Risks

The start/end split must reproduce the exact LEB allocation sequence: any mismatch between `alloc_lpt_leb()` and `realloc_lpt_leb()` can write to the wrong LEB. Space accounting is tight because the LPT is designed never to run out of space; regressions can surface only under large/big-LPT images or after repeated GC. COW and dirty flags require correct memory ordering around concurrent readers. The source snapshot shows duplicated-looking statements in some local blocks, so a compile and focused review are important signals before trusting generated reports from this subset.

## Test/Build Signals

Build signals are a UBIFS-enabled kernel compile and warnings around the LPT commit functions. Runtime signals include mounting writable UBIFS images, forcing many commits, exercising both small and big LPT geometry, enabling UBIFS lprops debug checks, and running power-cut tests that interrupt after LPT layout, during cnode writes, and before/after master-node commit. Authentication tests should verify `hash_lpt` changes only with real LPT content changes.
