# Research: sources/linux/fs/ubifs/tnc_commit.c

## Purpose
`tnc_commit.c` implements the TNC side of UBIFS commit. It collects dirty znodes, assigns new on-flash positions for index nodes, writes the new index, updates index accounting, preserves the old index until commit safety points, and frees obsolete znodes when commit completes.

## Important APIs and Data Structures
- `ubifs_tnc_start_commit(struct ubifs_info *c, struct ubifs_zbranch *zroot)` prepares dirty znodes, lays out new index-node positions, updates budgeting/index-size accounting, saves dirty index LEB numbers, and returns the new root branch.
- `ubifs_tnc_end_commit(struct ubifs_info *c)` writes laid-out index nodes and finalizes in-memory TNC state.
- `make_idx_node()` serializes a znode into an on-flash `struct ubifs_idx_node`, updates branch/root positions and hashes, and clears dirty/COW flags for in-gap writes under `tnc_mutex`.
- `layout_in_gaps()` and `layout_leb_in_gaps()` place dirty znodes into obsolete index-node gaps when insufficient empty LEBs are available.
- `layout_in_empty_space()` assigns positions in the current index head and newly allocated empty LEBs.
- `write_index()` serializes and writes laid-out index nodes during commit end.
- `free_obsolete_znodes()`, `return_gap_lebs()`, `alloc_idx_lebs()`, and `free_unused_idx_lebs()` manage commit resources and znode/kprops cleanup.
- `c->cnext`, `c->enext`, `c->ilebs`, `c->gap_lebs`, `c->ileb_buf`, `c->cbuf`, and dirty/COW flags are central commit state.

## Control Flow
Start commit locks `tnc_mutex`, checks the TNC, builds a circular `cnext` list of dirty znodes with `get_znodes_to_commit()`, and marks each dirty znode `COW_ZNODE`. It tries to allocate empty index LEBs. If allocation returns `-ENOSPC`, it enables the in-the-gaps method.

Layout first tries `layout_in_gaps()` if needed. That scans dirty index LEBs with `ubifs_scan()`, determines whether scanned index nodes are still in the old/current index, and uses obsolete gaps for new dirty znodes. Remaining znodes are laid out by `layout_in_empty_space()`, which assigns positions in the index head and allocated LEBs while updating lprops. Start commit then destroys the old-index RB-tree, snapshots `c->zroot` to the caller, saves dirty index LEB numbers, and updates budgeting's committed index size.

End commit first returns gap LEBs to normal state, then `write_index()` serializes and writes the index nodes that were only laid out in empty space. It updates hashes in both commit-parent and live-parent branches under `tnc_mutex`, clears `DIRTY_ZNODE` before `COW_ZNODE` with memory barriers, writes aligned buffers to LEBs, and updates `c->ihead_lnum`/`c->ihead_offs`. Finally it locks `tnc_mutex`, frees obsolete znodes, increments clean counters for surviving committed znodes, clears `c->cnext`, and frees allocated LEB arrays.

## Dependencies
This file depends on TNC dirty/COW semantics and old-index RB-tree helpers from `tnc.c`, znode serialization rules and branch hashes from UBIFS key/hash helpers, generic scanning from `scan.c`, lprops allocation/update helpers, budgeting fields in `c->bi`, write I/O helpers (`ubifs_leb_change`, `ubifs_leb_write`), and debug checks.

It relies on `tnc_mutex` for layout phases that mutate live TNC metadata, but `write_index()` deliberately runs mostly without the mutex so foreground I/O can continue, using COW flags and short hash-update critical sections.

## Integration Points
The main UBIFS commit subsystem calls `ubifs_tnc_start_commit()` before writing master/log state and `ubifs_tnc_end_commit()` when finalizing the commit. `tnc.c` foreground mutations see `COW_ZNODE` and copy znodes instead of changing nodes being committed. `shrinker.c` skips `cnext` znodes until commit end. `scan.c` enables in-gap layout by identifying obsolete media ranges.

## Risks
- The old index must remain intact until the new index is safely committed. Incorrect `old_idx` lookup, gap selection, or dirt accounting can corrupt recovery after power loss.
- `write_index()` clears dirty and COW flags without holding `tnc_mutex` for the full write. The memory-barrier order is intentional; changing it can make foreground mutations miss COW requirements.
- In-gap layout rewrites dirty index LEBs atomically with `ubifs_leb_change()`. Misidentifying live nodes as obsolete would destroy the committed index.
- `gap_lebs` can need `krealloc()` because index LEB counts may grow while finding dirty index LEBs; out-of-bounds handling here is a known edge.
- Lprops and budgeting updates are interleaved with layout. Incorrect free/dirty/taken flags can lead to ENOSPC loops or invalid free-space reporting.
- Commit failure leaves `cnext` state for `tnc_destroy_cnext()` to clean; callers must set commit state consistently.

## Test and Build Signals
- Commit tests should cover no dirty znodes, small commits in current index head, commits requiring new empty LEBs, and forced in-the-gaps commits.
- ENOSPC and fault-injection tests should hit allocation failure, lprops update failure, scan failure, and write failure paths.
- Power-cut/recovery tests should verify the old index remains usable until commit completion and the new root becomes active only when safe.
- Concurrency tests should mutate TNC during `write_index()` and verify COW copies are made.
- Debug builds with index checking should exercise the random forced `-ENOSPC` path in `alloc_idx_lebs()`.
