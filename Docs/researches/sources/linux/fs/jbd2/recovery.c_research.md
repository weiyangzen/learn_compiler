# Research: sources/linux/fs/jbd2/recovery.c

## Purpose
This file implements JBD2 journal replay after an unclean shutdown and the related "skip recovery" path used when recovery records should be ignored. It scans the circular journal log, validates descriptor and commit checksums, builds revoke state, replays unrevoked metadata blocks to the filesystem device, and invokes fast commit replay callbacks when fast commit areas are present.

## Important APIs and Data Structures
The main entry points are `jbd2_journal_recover()` and `jbd2_journal_skip_recovery()`. `struct recovery_info` carries pass-to-pass state: start/end transaction IDs, the recovered head block, replay counts, revoke counts, and revoke hits. Internal helpers include `jread()` for mapped journal block reads with readahead, `do_one_pass()` for the scan/revoke/replay state machine, checksum verifiers for descriptor/commit/tag data, `jbd2_do_replay()` for copying logged blocks to `j_fs_dev`, and `scan_revoke_records()` for revoke block parsing.

## Control Flow
Recovery first checks whether the in-memory tail from the superblock is zero, in which case the journal is clean and only the next transaction sequence/head are initialized. Otherwise it performs `PASS_SCAN` to find the end of valid transactions, `PASS_REVOKE` to record revoked blocks, and `PASS_REPLAY` to restore valid logged blocks. The scan walks descriptor, commit, and revoke blocks in sequence-number order with wraparound at the journal end. Descriptor blocks either advance over tagged data blocks or replay them; commit blocks validate transaction completion; revoke blocks count or install revoke records. After passes finish, the next transaction sequence and head are set, revoke state is cleared, the filesystem device is synced, writeback errors are checked, and an optional flush is issued for barrier-enabled journals.

## Dependencies
The code depends on `journal_t` superblock fields, JBD2 feature helpers, block mapping via `jbd2_journal_bmap()`, buffer-head reads and writes, CRC32 and JBD2 checksum helpers, revoke APIs from `revoke.c`, block-device sync/flush APIs, and optional fast commit replay callbacks supplied through the journal object.

## Integration Points
`journal.c` calls `jbd2_journal_recover()` during `jbd2_journal_load()` and calls `jbd2_journal_skip_recovery()` from journal wipe logic. Revoke recovery records are installed through `jbd2_journal_set_revoke()` and tested through `jbd2_journal_test_revoke()`. Fast commit replay is delegated through `journal->j_fc_replay_callback`, allowing filesystem-specific replay logic to consume fast commit blocks while the common recovery engine controls pass ordering.

## Risks
Recovery must distinguish stale journal contents from real corruption; checksum failures during scan can be interpreted with commit-time ordering, but non-scan passes treat bad checksums as fatal. Incorrect revoke parsing can replay deleted metadata over newly reused blocks. The replay path writes directly to the filesystem block device and relies on later sync/flush/error checks for durability. Large revoke counts can require a bigger replay hash table, and allocation failures fall back to the default table with possible performance degradation.

## Test and Build Signals
Build coverage requires JBD2 recovery code with buffer-head, CRC, block-device, and revoke support. Runtime signals include clean mounts skipping recovery, dirty mounts logging replay/revoke counts, correct `j_transaction_sequence` and `j_head` after recovery, detection of `-EFSBADCRC` on corrupted descriptors or data tags, `-EFSCORRUPTED` on invalid journal offsets, successful fast commit callback traversal when the fast commit feature is present, and correct suppression of replay for blocks covered by revoke records.
