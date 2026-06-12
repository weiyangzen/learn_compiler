# Research: sources/linux/fs/jbd2/checkpoint.c

## Purpose
This file implements JBD2 checkpointing, which writes committed transaction buffers back to their home filesystem locations so journal log space can be reused. It also manages checkpoint list cleanup, shrinking, and transaction dropping.

## Important APIs and Data Structures
Public functions include `__jbd2_log_wait_for_space`, `jbd2_log_do_checkpoint`, `jbd2_cleanup_journal_tail`, `jbd2_journal_shrink_checkpoint_list`, `__jbd2_journal_clean_checkpoint_list`, `jbd2_journal_destroy_checkpoint`, `__jbd2_journal_remove_checkpoint`, `jbd2_journal_try_remove_checkpoint`, `__jbd2_journal_insert_checkpoint`, and `__jbd2_journal_drop_transaction`. Key structures are `journal_t`, `transaction_t`, `struct journal_head`, checkpoint circular lists through `b_cpnext/b_cpprev`, and transaction circular lists through `t_cpnext/t_cpprev`.

## Control Flow
`__jbd2_log_wait_for_space` waits until enough log blocks are free by checkpointing old transactions, cleaning the journal tail, waiting for a committing transaction, or aborting if no progress is possible. `jbd2_log_do_checkpoint` cleans the tail, selects the oldest checkpoint transaction, writes dirty checkpoint buffers in batches, waits on busy buffers, removes clean buffers, and retries if concurrent commits changed state. `jbd2_cleanup_journal_tail` advances the journal superblock tail after checkpointed blocks are safely flushed. Shrink and destroy helpers scan checkpoint lists to release clean buffers under memory pressure or abort cleanup. Insert/remove helpers maintain buffer and transaction list membership and free finished transactions when their checkpoint list becomes empty.

## Dependencies
The file depends on `linux/jbd2.h`, buffer-head I/O, block-device flushes, percpu counters, journal locking (`j_state_lock`, `j_list_lock`, `j_checkpoint_mutex`), transaction state, and JBD2 tracepoints.

## Integration Points
`commit.c` inserts buffers into checkpoint lists after commit and later marks transactions `T_FINISHED`, enabling this file to drop them. Transaction and journal management code calls checkpointing when log space is low, during cleanup, and during journal destruction.

## Risks
Checkpointing is concurrency-heavy: buffers may be locked, dirty, relogged into newer transactions, or removed while locks are dropped. Advancing the journal tail before home-location writes are durable risks metadata loss. The code must avoid deadlocks with the committing transaction by temporarily dropping `j_checkpoint_mutex` in specific wait paths.

## Test and Build Signals
Signals include tracepoints `jbd2_checkpoint`, `jbd2_checkpoint_stats`, `jbd2_shrink_checkpoint_list`, and `jbd2_drop_transaction`. Stress tests should fill small journals, force checkpoints, inject writeback errors, run memory reclaim against checkpoint lists, unmount with pending checkpoints, and replay after crash.
