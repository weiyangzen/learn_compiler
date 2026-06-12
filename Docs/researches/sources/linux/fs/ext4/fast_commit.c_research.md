# Research: sources/linux/fs/ext4/fast_commit.c

## Purpose
`fast_commit.c` implements ext4 fast commits: a fine-grained journal delta path that records selected metadata changes as TLV records and replays them after a crash. It tracks eligible inode, dentry, and block-range changes in memory, writes compact fast commit records into JBD2 fast commit space during fsync, falls back to full commits for unsupported operations, and contains the scan/replay recovery logic.

## Important APIs and Data Structures
Public entry points include `ext4_fc_init_inode()`, `ext4_fc_del()`, `ext4_fc_mark_ineligible()`, `ext4_fc_track_unlink()`, `ext4_fc_track_link()`, `ext4_fc_track_create()`, `ext4_fc_track_inode()`, `ext4_fc_track_range()`, `ext4_fc_commit()`, `ext4_fc_record_regions()`, `ext4_fc_replay_check_excluded()`, `ext4_fc_replay_cleanup()`, `ext4_fc_init()`, `ext4_fc_info_show()`, `ext4_fc_init_dentry_cache()`, and `ext4_fc_destroy_dentry_cache()`.

The core in-memory queues are `s_fc_q[FC_Q_MAIN/STAGING]` for inodes and `s_fc_dentry_q[FC_Q_MAIN/STAGING]` for dentry updates. Per-inode state includes `i_fc_list`, `i_fc_dilist`, `i_fc_lblk_start`, `i_fc_lblk_len`, `i_sync_tid`, `i_fc_lock`, and state bits such as `EXT4_STATE_FC_FLUSHING_DATA` and `EXT4_STATE_FC_COMMITTING`.

On-disk TLVs use the structures and tags from `fast_commit.h`. Replay state tracks valid tag count, expected block offset, CRC, allocation-exclusion regions, and modified inodes.

## Control Flow
Tracking starts from ext4 mutation paths. Dentry tracking records create/link/unlink operations unless encrypted filenames require ineligibility. Inode tracking waits for any active fast commit on that inode, then enqueues it. Range tracking merges modified logical block ranges and rejects inline-data cases by marking fast commits ineligible.

`ext4_fc_commit()` is called from fsync. It begins a JBD2 fast commit, checks global ineligibility, temporarily raises I/O priority, and calls `ext4_fc_perform_commit()`. The commit path marks queued inodes as flushing, submits and waits for their data, clears flushing bits, locks journal updates to mark inodes committing, optionally flushes the filesystem device when the journal device differs, emits a head TLV if starting a new fast commit stream, writes dentry TLVs, writes range and inode TLVs for each committing inode, writes a tail TLV with CRC and transaction id, waits for buffers, ends the fast commit, and updates statistics. Failures or ineligibility call the JBD2 fallback path for a full commit.

Cleanup removes committed inode and dentry queue entries, wakes waiters, moves staging queues to main, clears ineligibility when the committed transaction has passed, and resets fast commit byte usage after full commits.

Replay has a scan pass and replay pass. The scan pass validates offsets, tag lengths, features, CRCs, and tails, counts replayable tags, and records physical add-range regions to exclude from replay-time allocation. The replay pass dispatches TLVs to link, unlink, create, inode snapshot, add-range, and del-range handlers. It rewrites raw inode metadata, marks inodes used, updates extent mappings, marks old blocks free during mapping changes, and at the end rebuilds block bitmaps and counters for all modified inodes.

## Dependencies
The implementation depends on ext4 core metadata helpers, extents, mballoc, JBD2 fast commit callbacks and buffers, buffer-head I/O, block-device flushes, wait-bit synchronization, per-inode and superblock locks, tracepoints, inode/dentry operation helpers from ext4 namei paths, and TLV definitions from `fast_commit.h`.

## Integration Points
`fsync.c` calls `ext4_fc_commit()` for regular-file fsyncs on journaled filesystems. Ext4 create, link, unlink, write, truncate, extent, xattr, verity, migration, rename, resize, and related mutation paths either track eligible changes or call `ext4_fc_mark_ineligible()`. JBD2 calls the registered replay and cleanup callbacks set by `ext4_fc_init()`. `ialloc.c` cooperates with replay through `EXT4_FC_REPLAY` and `ext4_mark_inode_used()`.

## Risks
Fast commit correctness depends on idempotent replay. Commit code records target filesystem state rather than procedural operations, and replay tolerates missing links or existing links. Any new tracked operation must preserve that property or force full commits.

Lock ordering and wait bits are sensitive: `s_fc_lock` protects global queues, `i_fc_lock` protects per-inode fast commit fields, and code must avoid sleeping with `i_data_sem` held when waiting for commit completion. Tail CRC and transaction id validation are the atomicity boundary; bad length validation could make replay parse past buffer ends. Replay-time allocation exclusion is necessary so the allocator does not reuse blocks that later TLVs will need.

The code intentionally falls back for xattrs, encrypted filenames, journal-data inodes, directory renames, fallocate range operations, verity, migration, move extents, and other unsupported cases. Missing an ineligibility marker around such operations could produce unreplayable logs.

## Test and Build Signals
Build coverage requires fast commit, extents, mballoc, and JBD2 callback interfaces. Runtime signals include successful fsync fast commits, full-commit fallback statistics, valid `ext4_fc_info_show()` output, dentry create/link/unlink replay, add-range and del-range replay, inode snapshot replay, CRC rejection of torn fast commit areas, crash tests with multiple tails in one fast commit area, encrypted-name fallback, inline-data fallback, and replay tests that ensure block bitmaps and inode block counts are rebuilt correctly.
