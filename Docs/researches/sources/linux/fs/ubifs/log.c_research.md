# Research: sources/linux/fs/ubifs/log.c

## Purpose
`log.c` implements UBIFS journal log manipulation. The log is a fixed flash area that records reference nodes to bud LEBs and commit-start nodes; actual filesystem data lives in buds. This file tracks buds, writes log references, starts/ends/post-processes commits, and consolidates the log after repeated failed commits.

## Important APIs and Data Structures
- `struct ubifs_bud` entries are stored in `c->buds` rbtree by LEB number and in per-journal-head `buds_list` lists.
- `ubifs_search_bud()` finds a bud by LEB; `ubifs_get_wbuf()` returns the journal-head write-buffer associated with a bud.
- `empty_log_bytes()` computes circular free space between `c->lhead_lnum:c->lhead_offs` and `c->ltail_lnum`.
- `ubifs_add_bud()` inserts a bud into the rbtree/list and accounts `c->bud_bytes`.
- `ubifs_add_bud_to_log()` writes a `UBIFS_REF_NODE`, updates log authentication state, checks log and bud size limits, optionally maps empty target LEBs, and adds the bud.
- `remove_buds()` moves closed buds to `c->old_buds` at commit start while preserving active journal-head buds.
- `ubifs_log_start_commit()`, `ubifs_log_end_commit()`, and `ubifs_log_post_commit()` implement the log-side commit lifecycle.
- `ubifs_consolidate_log()` rewrites log contents without duplicate references or failed extra commit-start nodes.
- `struct done_ref` tracks already copied references during consolidation.

## Control flow
Normal journal-head switching calls `ubifs_add_bud_to_log()`. That path locks `c->log_mutex`, verifies enough circular log space remains for the new ref and the next commit, verifies total bud bytes stay under mount-time limits, may request background commit, unmaps a new log LEB if the log head wraps, maps an empty bud LEB when the reference starts at offset zero, writes the ref node, updates log hash state, advances `lhead_offs`, and inserts the bud.

At commit start, UBIFS writes one commit-start node plus references for currently open journal heads to a fresh log LEB. It resets the log hash, pads to `min_io_size`, unmaps the destination log LEB, writes the batch, records the new tail candidate, removes closed buds into `old_buds`, and temporarily drops `min_log_bytes` to let writers use remaining log space during commit.

At commit end, it advances `ltail_lnum`, restores `min_log_bytes`, subtracts committed bud bytes, checks accounting, and writes the master node. Post-commit then returns old buds to lprops, frees their memory and log hashes, and unmaps old log LEBs from the previous tail to the new tail.

Consolidation scans log LEBs from tail to head, copies only the first commit-start node and the first ref for each bud LEB into a compact buffer, writes compacted LEBs with `ubifs_leb_change()`, unmaps remaining old log LEBs, and updates the log head.

## Dependencies
- Uses node preparation and LEB wrappers from `io.c`: `ubifs_write_node()`, `ubifs_leb_write()`, `ubifs_leb_unmap()`, `ubifs_leb_map()`, and `ubifs_leb_change()`.
- Uses log ring helper `ubifs_next_log_lnum()` and master update `ubifs_write_master()`.
- Uses lprops allocator return path `ubifs_return_leb()` for old buds.
- Uses scan helpers `ubifs_scan()` and `ubifs_scan_destroy()` for consolidation.
- Uses authentication hash helpers `ubifs_shash_init()`, `ubifs_shash_update()`, and `ubifs_shash_copy_state()`.
- Uses kernel rbtree/list/spinlock/mutex primitives.

## Integration points
- Journal reservation calls `ubifs_add_bud_to_log()` whenever a journal head switches to a new bud LEB.
- Commit orchestration calls start/end/post-commit functions around index commit and master-node updates.
- Recovery/replay scans the log refs and commit-start nodes that this file writes.
- GC and lprops cannot reclaim old buds until `ubifs_log_post_commit()` returns them after recovery no longer needs the old journal.
- Authentication uses copied log hash state per journal head so later bud writes can extend the correct authenticated chain.

## Risks
- Circular log free-space accounting must always preserve room for the next commit-start batch; otherwise commit can deadlock.
- Bud byte accounting bounds mount-time replay cost, so missed increments/decrements can cause either unnecessary commits or unsafe journal growth.
- Open buds are half-indexed at commit; `remove_buds()` must preserve the correct new `bud->start` offset.
- Old buds and old log LEBs must not be released before commit completion, or recovery after a crash can lose the previous consistent journal.
- Consolidation must avoid duplicate refs while retaining enough commit context; failure when the log is still too full returns `-EINVAL`.

## Test/build signals
- Build coverage should include authenticated and non-authenticated UBIFS.
- Runtime tests should create many bud switches, force background commit thresholds, and verify log wrapping.
- Crash-recovery tests should interrupt at commit start, commit end before master write, and post-commit old-log unmap.
- Debug checks include `dbg_check_bud_bytes()` and recovery log consolidation paths after simulated repeated failed commits.
