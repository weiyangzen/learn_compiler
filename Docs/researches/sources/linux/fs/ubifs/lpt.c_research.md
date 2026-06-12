# Research: sources/linux/fs/ubifs/lpt.c

## Purpose

`lpt.c` implements the UBIFS LEB Properties Tree (LPT) area: the on-flash tree that records free, dirty, and flag state for main-area logical eraseblocks. The file covers LPT geometry calculation, default LPT creation during formatting, bit-level node packing/unpacking, lazy tree loading, lookup and dirty lookup of LEB properties, authenticated LPT hashing, read/write initialization, scanning, and debug consistency checks.

The LPT is described as a small self-contained filesystem between the log and orphan areas. It supports a small model, where the entire LPT can be rewritten cheaply, and a big model, where LPT garbage collection and an `lsave` table reduce mount-time scans.

## Important APIs/Data Structures

- `ubifs_calc_lpt_geom()` calculates and validates LPT sizes, fanout-derived counts, bit widths, and minimum space requirements.
- `ubifs_create_dflt_lpt()` builds the initial LPT contents, `ltab`, optional `lsave`, root location, and LPT hash for a new filesystem image.
- `ubifs_pack_pnode()`, `ubifs_pack_nnode()`, `ubifs_pack_ltab()`, and `ubifs_pack_lsave()` serialize LPT nodes into compact bit-packed on-flash records.
- `ubifs_unpack_nnode()` plus local `unpack_pnode()`, `unpack_ltab()`, and `unpack_lsave()` reverse that encoding and validate CRC/type fields.
- `ubifs_read_nnode()`, `ubifs_get_nnode()`, `ubifs_get_pnode()`, and `ubifs_pnode_lookup()` lazily populate the in-memory LPT tree.
- `ubifs_lpt_lookup()` and `ubifs_lpt_lookup_dirty()` are the main property lookup entry points.
- `ubifs_lpt_calc_hash()` authenticates LPT state by hashing packed pnodes; `lpt_check_hash()` compares the result with the master node.
- `ubifs_lpt_init()` allocates read/write support state and reads `ltab`/`lsave`.
- `ubifs_lpt_scan_nolock()` traverses a logical LEB range and optionally materializes scan-path nodes.

Primary structures are `struct ubifs_nnode`, `struct ubifs_pnode`, `struct ubifs_lprops`, `struct ubifs_lpt_lprops`, `struct ubifs_nbranch`, and the local `struct lpt_scan_node`.

## Control Flow

Mount or format starts by calculating geometry with `do_calc_lpt_geom()` through either `ubifs_calc_lpt_geom()` or `calc_dflt_lpt_geom()`. Default creation then writes pnodes, nnodes, `ltab`, and possibly `lsave` sequentially across LPT LEBs, updating `c->lpt_lnum`, `c->lpt_offs`, head offsets, and LPT area free/dirty accounting.

At mount, `ubifs_lpt_init(rd, wr)` calls `lpt_init_rd()` to allocate `ltab`, node buffers, lprops heaps, dirty-index heap, read `ltab`, and verify the authenticated LPT hash when authentication is enabled. If write support is requested, `lpt_init_wr()` allocates commit-side buffers, reads `lsave` for big LPT, and unmaps LPT LEBs known to be empty.

Lookups descend from the root. Missing children are read from flash on demand; a zero branch location synthesizes an all-empty subtree. Dirty lookups copy-on-write nodes when needed so commit-side readers do not see mutable committed nodes.

Scanning walks from `start_lnum` to `end_lnum`, building a temporary path from tree nodes or flash-loaded stack nodes, invokes a callback for each `lprops`, and can add scan-path nodes to the in-memory LPT if the callback requests it.

## Dependencies

This file includes `ubifs.h`, `<linux/crc16.h>`, `<linux/math64.h>`, and `<linux/slab.h>`. It depends on UBIFS media I/O (`ubifs_leb_read`, `ubifs_leb_change`, `ubifs_leb_unmap`), authentication/hash helpers, lprops categorization and replacement helpers, allocation wrappers, debug dump/check hooks, and constants such as `UBIFS_LPT_FANOUT`, `LPROPS_*`, and LPT node type IDs.

## Integration Points

The master node supplies root/head/table locations and stores `hash_lpt`; `master.c` reads those fields and `lpt_commit.c` updates them during commit. The lprops subsystem uses `ubifs_lpt_lookup()` and `ubifs_lpt_lookup_dirty()` to classify and mutate main-area LEB state. Recovery and replay depend on initialized LPT state to mark journal/index heads as taken and adjust buds. Authentication integrates through the packed-pnode LPT hash.

## Risks

The compact bit-packing format is sensitive to geometry fields and endian/CRC handling; small mistakes corrupt every LPT lookup. Lazy loading must correctly synthesize unwritten subtrees and set pnode LEB numbers or it can misclassify real eraseblocks as empty. Dirty copy-on-write paths rely on flags and parent branches staying coherent across commits. Big-LPT `lsave` entries may reference resized-away LEB numbers, so the code explicitly ignores out-of-volume entries. Authentication only covers pnodes, making packing consistency important for hash stability.

## Test/Build Signals

Useful signals include a kernel build with UBIFS enabled, mounting freshly created small and big LPT images, remounting read-only/read-write, authenticated UBIFS mount tests, and power-cut style tests that force lazy loading after recovery. Debug checks in this file, especially `dbg_check_lpt_nodes()` and the LPT scan/lookup assertions, are direct consistency signals for geometry, branch locations, free/dirty accounting, and synthesized empty subtrees.
