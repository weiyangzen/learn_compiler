# Research: sources/linux/fs/ocfs2/journal.c

## Purpose
Implements OCFS2's JBD2 integration, transaction lifecycle, metadata checksum triggers, journal load/shutdown/wipe, node recovery, per-slot journal replay, local allocation/truncate-log cleanup handoff, quota recovery coordination, and periodic orphan directory scanning.

## Important APIs/data structures
- `ocfs2_start_trans()`, `ocfs2_commit_trans()`, `ocfs2_extend_trans()`, `ocfs2_assure_trans_credits()`, and `ocfs2_allocate_extend_trans()` wrap JBD2 transaction handles with OCFS2 barriers and accounting.
- `ocfs2_journal_access_*()` variants install metadata-type-specific ECC triggers before dirtying dinodes, extent blocks, refcount blocks, group descriptors, directory blocks, xattr blocks, quota blocks, and dx blocks.
- `ocfs2_journal_alloc()`, `ocfs2_journal_init()`, `ocfs2_journal_load()`, `ocfs2_journal_shutdown()`, and `ocfs2_journal_wipe()` manage the local journal lifecycle.
- `ocfs2_recovery_map` tracks nodes needing recovery; `ocfs2_replay_map` tracks offline slots needing orphan replay.
- `ocfs2_complete_recovery()` consumes queued localalloc, truncate-log, quota, and orphan cleanup items.
- `ocfs2_recovery_thread()` and `__ocfs2_recovery_thread()` orchestrate cluster recovery work.
- Orphan scan helpers periodically queue orphan recovery for all slots using a cluster-wide sequence number.

## Control flow
Normal transactions start by checking read-only state, taking `sb_start_intwrite()` and the journal transaction barrier, and starting a JBD2 handle. Non-local mounts increment `j_num_trans`. Commit stops the JBD2 handle and releases the barrier for non-nested handles. The commit thread sleeps on `checkpoint_event`, flushes all pending transactions with `jbd2_journal_flush()`, increments OCFS2's transaction id, resets transaction count, wakes downconvert waiters, and signals checkpoint waiters.

Journal initialization gets the local journal system inode, marks it as a journal, locks it with recovery semantics, validates minimum size, initializes JBD2 from the inode, records dirty state, installs ordered-data callbacks, and sets commit interval/barrier flags. Load calls `jbd2_journal_load()`, clears prior journal errors, optionally flushes replayed content, marks the journal dirty, and starts the commit thread for clustered mounts. Shutdown stops commit work, flushes local journals when needed, destroys JBD2 state, marks the journal clean if safe, unlocks the journal inode, and frees the OCFS2 journal object.

Recovery queues dead nodes, waits for mount state, takes the super lock, computes offline replay slots, replays each dead node journal after checking recovery generation, clears localalloc and truncate-log files into copied dinodes, clears the slot, queues completion work, refreshes generation numbers, and queues quota/orphan cleanup. Completion work later returns unused localalloc clusters, flushes truncate logs, recovers orphan dirs, and finishes quota recovery outside the fragile journal replay context.

## Dependencies
This file depends on JBD2, kernel kthreads, workqueues, wait queues, writeback, random timing, block buffer I/O, and OCFS2 allocation, blockcheck, directory, DLM, extent map, heartbeat, inode, localalloc, slot map, super, sysfile, uptodate, quota, file, namei, truncate-log, and tracing helpers.

## Integration points
Every OCFS2 metadata update uses the transaction and journal access helpers. DLM lock downconversion uses transaction ids and checkpoint wait queues to decide when metadata locks can be dropped. Mount and unmount call journal init/load/shutdown and recovery setup/teardown. Heartbeat and slot-map code call `ocfs2_recovery_thread()` and `ocfs2_mark_dead_nodes()`. Inode deletion and orphan recovery coordinate through orphan directory state maintained here.

## Risks
Transaction barrier handling must remain balanced across nested and non-nested JBD2 handles. Dirty metadata must always call the correct `ocfs2_journal_access_*()` helper before `ocfs2_journal_dirty()` so ECC triggers and metadata cache transaction ids are correct. Recovery has several race controls: generation checks avoid replaying a slot already recovered by another node, recovery-map locking prevents duplicate node recovery, and orphan wipe counters avoid deadlocks with `delete_inode()`. Failure to queue second-phase cleanup can leak free space until fsck, while failure during journal replay can require unmount.

## Test/build signals
Build coverage requires JBD2, OCFS2 quota, localalloc, truncate log, DLM, and metadata ECC trigger definitions. Runtime signals include clean mount/load with dirty and clean journals, commit thread progress, fsync/checkpoint completion, node death recovery, offline-slot orphan replay, quota recovery after node failure, orphan scan sequence behavior, and correct transition to read-only/error state on aborted journal or metadata write errors.
