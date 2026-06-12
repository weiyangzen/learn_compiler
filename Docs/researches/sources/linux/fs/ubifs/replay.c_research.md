# Research: sources/linux/fs/ubifs/replay.c

## Purpose

`replay.c` implements UBIFS journal replay during mount. It scans the log to discover journal buds, scans each bud to collect uncommitted nodes, sorts replay entries by sequence number, applies them to the in-memory TNC, updates LEB properties and journal heads, and accumulates size-recovery information when mounting after an unclean unmount.

## Important APIs/Data Structures

- `ubifs_replay_journal()` is the top-level replay entry point.
- `replay_log_leb()` scans log LEBs, validates commit-start and reference nodes, updates log hash state, and builds `c->replay_buds`.
- `replay_bud()` scans or recovers a bud LEB, authenticates its scan nodes, converts nodes into replay entries, and calculates free/dirty space.
- `apply_replay_list()` sorts by sequence number and applies entries with `apply_replay_entry()`.
- `set_buds_lprops()` updates lprops for all replayed buds.
- `ubifs_validate_entry()` validates dent/xent nodes.

The local `struct replay_entry` stores node location, key, hash, deletion flag, sequence number, name for hash-key entries, and truncation/size data. `struct bud_entry` pairs an on-flash bud with reference-node sequence number and computed free/dirty accounting.

## Control Flow

Replay begins by marking the index head LEB as taken through `take_ihead()` and verifying `ihead_offs` matches current lprops free space. It sets `c->replaying`, initializes the log tail/head, and walks log LEBs with `replay_log_leb()` until the end of the log is reached.

The first log node must be a commit-start node for `c->cmt_no`; its sequence number becomes `c->cs_sqnum`, which separates current log records from stale older records. Reference nodes are validated with `validate_ref()`, authenticated hash state is updated, and new buds are registered with `add_replay_bud()`.

`replay_buds()` scans buds in reference order. If recovery is needed and a bud is the last in its journal head, `ubifs_recover_leb()` is used; otherwise normal scanning is used. Authentication nodes are checked by `authenticate_sleb()`, allowing unauthenticated trailing nodes only for the last bud. Data, inode, dent, xent, and truncation nodes are inserted into `c->replay_list`; deletion entries are encoded from zero-link inode nodes, dent/xent nodes with zero `inum`, and truncation nodes.

After all buds are scanned, `apply_replay_list()` sorts entries by `sqnum` and applies them to the TNC. Hash-key names use name-aware TNC operations; inode deletion removes the whole inode unless a later replayed inode node relinks it; truncation removes a data-key range. When `c->need_recovery` is set, applied entries also feed size recovery. Finally, `set_buds_lprops()` updates each bud LEB's free/dirty/taken state and seeks journal write-buffers to the latest bud endpoints.

## Dependencies

This file includes `ubifs.h`, `<linux/list_sort.h>`, and `<crypto/hash.h>`. It depends on scanner/recovery functions, authentication hash/HMAC helpers, TNC add/remove APIs, lprops locking and updates, bud tracking, write-buffer seeking, key helpers, endian conversion, and size recovery in `recovery.c`.

## Integration Points

`master.c` provides `c->lhead_lnum`, `c->cmt_no`, `c->ihead_lnum`, and sequence baselines. `recovery.c` supplies log/bud recovery and size accumulation/fixup. `misc.h` supplies lprops locking, TNC lookup helpers, and log LEB wraparound. `lpt.c` serves lprops dirty lookups used to mark journal/index heads. After replay, later commit and GC paths rely on the rebuilt TNC, bud tree, and lprops state.

## Risks

Replay ordering is critical: entries are discovered by bud/log scan order but applied by sequence number. Incorrect sorting or duplicate sequence handling can resurrect stale nodes or lose deletes. Only last buds may contain power-cut corruption; misidentifying a last bud affects recovery strictness. Authentication permits unauthenticated trailing nodes only on the last bud, so journal-head ordering and `is_last_bud()` compatibility logic are security-sensitive. Lprops dirty accounting must handle GC'd buds whose pre-replay lprops no longer describe the actual empty start state.

## Test/Build Signals

Signals include clean mount replay with empty and nonempty logs, multi-head journal workloads, dent/xent validation failures, truncation replay, zero-link inode deletion and O_TMPFILE relink cases, authenticated replay with trailing unauthenticated last-bud nodes, and power-cut tests at log ref writes and bud writes. Build should cover list sorting, crypto hash use, and all UBIFS node-type switch cases.
