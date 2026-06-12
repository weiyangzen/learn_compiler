# Research: sources/linux/fs/jbd2/journal.c

## Purpose
This file is the central lifecycle and utility implementation for JBD2 journals. It initializes `journal_t` instances from block devices or journal inodes, loads and validates journal superblocks, starts and stops the `kjournald2` commit thread, manages log space and superblock tail updates, exposes fast commit helpers, handles journal flush/wipe/abort/error state, owns JBD2 memory caches, and attaches `journal_head` metadata to buffer heads.

## Important APIs and Data Structures
The exported surface includes journal creation and teardown (`jbd2_journal_init_dev()`, `jbd2_journal_init_inode()`, `jbd2_journal_load()`, `jbd2_journal_destroy()`), commit control (`jbd2_log_start_commit()`, `jbd2_log_wait_commit()`, `jbd2_journal_start_commit()`, `jbd2_journal_force_commit()`), fast commit buffer APIs (`jbd2_fc_begin_commit()`, `jbd2_fc_get_buf()`, `jbd2_fc_wait_bufs()`, `jbd2_fc_release_bufs()`), feature APIs, and abort/error APIs. Key structures are `journal_t`, `journal_superblock_t`, `transaction_t`, `journal_head`, `jbd2_inode`, the per-journal shrinker, and slab caches for journal heads, handles, inodes, transactions, revoke objects, and block-sized frozen data.

## Control Flow
Initialization flows through `journal_init_common()`, which loads the on-disk superblock, validates feature and checksum state, initializes locks/wait queues/revoke tables/write buffers/shrinker state, and marks the journal aborted until recovery succeeds. `jbd2_journal_load()` creates any needed block-size slab, calls recovery, clears the initial abort state, resets dynamic journal fields, writes the new tail when needed, and starts `kjournald2`. The journal thread sleeps on commit requests or transaction expiry, calls `jbd2_journal_commit_transaction()`, handles freezer state, and exits when `JBD2_UNMOUNT` is set. Destruction kills the thread, commits and checkpoints remaining transactions, marks a clean journal empty when possible, then releases proc entries, shrinkers, revoke tables, buffers, caches, and inode references.

## Dependencies
The file depends on core block and buffer-head APIs, `bmap()` for inode-backed journals, CRC/checksum helpers, wait queues, timers, kthreads, freezer support, procfs/seq_file when enabled, shrinker infrastructure, percpu counters, tracepoints, and JBD2 helpers from companion files such as commit, checkpoint, recovery, revoke, and transaction handling.

## Integration Points
Filesystems such as ext4 enter through the exported creation, transaction, flush, abort, and inode-data ordering APIs declared by JBD2. Recovery is delegated to `jbd2_journal_recover()`, checkpoint cleanup to checkpoint helpers, transaction commits to `jbd2_journal_commit_transaction()`, and revoke setup to revoke helpers. `/proc/fs/jbd2/<dev>/info` exposes journal statistics, and the shrinker integrates checkpointed journal heads with memory reclaim.

## Risks
Superblock validation is correctness-critical: bad feature combinations, wrong checksums, short journals, or bad inode block mappings abort loading. Tail updates use FUA because reusing journal space before the tail reaches stable storage can replay overwritten data after power loss. Fast commit sizing reduces the normal journal area, so feature enabling must recompute limits. The `journal_head` attach/detach path uses RCU-safe slabs, buffer private pointers, refcounts, and lock ordering that can cause use-after-free or corruption if violated. Abort state intentionally changes later transaction behavior to read-only or I/O-error returns.

## Test and Build Signals
Build coverage requires `CONFIG_JBD2` with block, buffer, kthread, shrinker, and optional procfs/debug support. Runtime signals include successful mount recovery followed by `JBD2_LOADED`, active `jbd2/<dev>` thread creation, valid `/proc/fs/jbd2` stats when procfs is enabled, clean unmount marking `s_start == 0`, correct handling of external and inode-backed journals, successful fast commit buffer allocation when the feature is enabled, and expected `-EIO`, `-EROFS`, `-EINVAL`, or `-EFSBADCRC` paths on aborts, bad mappings, invalid feature sets, and checksum failures.
