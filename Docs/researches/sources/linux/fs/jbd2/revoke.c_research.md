# Research: sources/linux/fs/jbd2/revoke.c

## Purpose
This file implements JBD2 revoke handling, which prevents stale journal records for freed or reused metadata blocks from being replayed after a crash. It maintains revoke hash tables during normal transactions, writes revoke descriptor records at commit time, and provides recovery-time lookup so replay skips blocks revoked by the same or later transaction.

## Important APIs and Data Structures
Important entry points include cache setup/teardown, `jbd2_journal_init_revoke()`, `jbd2_journal_destroy_revoke()`, `jbd2_journal_revoke()`, `jbd2_journal_cancel_revoke()`, `jbd2_clear_buffer_revoked_flags()`, `jbd2_journal_switch_revoke_table()`, `jbd2_journal_write_revoke_records()`, `jbd2_journal_set_revoke()`, `jbd2_journal_test_revoke()`, and `jbd2_journal_clear_revoke()`. `struct jbd2_revoke_record_s` stores a revoked block number and transaction sequence, while `struct jbd2_revoke_table_s` stores a power-of-two hash table of revoke-record lists. Buffer state bits cache revoke validity and revoked status.

## Control Flow
During a transaction, `jbd2_journal_revoke()` ensures the journal has the revoke feature, optionally forgets the supplied buffer, marks buffer revoke state, consumes revoke credits, and inserts a record into the running transaction's revoke table. If the block is later journaled again, `jbd2_journal_cancel_revoke()` clears buffer state and removes the matching record. At commit, `jbd2_journal_switch_revoke_table()` separates the committing table from the next running table, and `jbd2_journal_write_revoke_records()` serializes records into one or more `JBD2_REVOKE_BLOCK` descriptors before freeing them. During recovery, `jbd2_journal_set_revoke()` records the newest revoke sequence per block and `jbd2_journal_test_revoke()` decides whether a log block should be skipped.

## Dependencies
The revoke code depends on JBD2 journal/transaction structures, buffer-head state bits, list and hash helpers, slab and kvmalloc allocation, journal descriptor buffer allocation from `journal.c`, dirty buffer submission, checksumming helpers for revoke descriptors, and transaction credit accounting from `transaction.c`.

## Integration Points
Transaction code calls revoke cancellation when buffers gain write/create access and calls revoke creation when filesystem code frees metadata. Commit code switches revoke tables and asks this file to emit revoke records into the transaction log. Recovery calls the set/test/clear APIs while scanning and replaying. The journal initialization path creates two revoke tables so one can belong to the running transaction while the other belongs to the committing transaction.

## Risks
Revoke ordering is subtle: a block revoked after journaling must override the log entry, while journaling after revoke must cancel the revoke. Incorrect buffer revoke-valid caching can leave stale records or clear needed ones. Credit exhaustion in `jbd2_journal_revoke()` is treated as an I/O-style failure. The committing revoke table is lockless by design because only `kjournald2` should touch it; violating that ownership would corrupt lists. Recovery-time hash-table sizing can affect replay performance on malicious or revoke-heavy journals.

## Test and Build Signals
Build coverage requires JBD2 revoke caches, list/hash helpers, and descriptor-buffer support. Runtime signals include revoke feature enablement when revokes are first used, no duplicate revoke assertion failures for the same buffer lifecycle, revoke descriptor blocks with correct 32-bit or 64-bit record widths, recovery replay counts showing revoke hits, clean empty revoke tables at destroy time, and correct behavior when metadata blocks are freed and then reallocated in the same or later transactions.
