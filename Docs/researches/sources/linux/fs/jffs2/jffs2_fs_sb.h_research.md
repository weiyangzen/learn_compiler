# Research: sources/linux/fs/jffs2/jffs2_fs_sb.h

## Purpose
Defines the per-superblock JFFS2 control structure, mount options, global accounting fields, eraseblock lists, locks, write-buffer state, summary state, and xattr state.

## Important APIs/data structures
- `struct jffs2_mount_opts` stores compression override and reserved-pool settings.
- `struct jffs2_sb_info` is the central filesystem state object, commonly named `c`.
- Accounting fields include flash, used, dirty, wasted, free, erasing, bad, sector, and unchecked sizes.
- Block lists classify eraseblocks as clean, dirty, very dirty, erasable, erasing, free, bad, and related transitional states.
- Locks and waits include `alloc_sem`, `erase_completion_lock`, `erase_wait`, `inocache_lock`, `inocache_wq`, and `erase_free_sem`.
- Optional write-buffer and xattr fields are compiled under their respective configs.

## Control flow
This header has no executable flow, but its fields define the state machine used across mount, allocation, GC, erase, write-buffer flushing, and inode-cache operations. Flags distinguish read-only, scanning, and building phases.

## Dependencies
- Includes Linux types, spinlocks, workqueues, completions, mutexes, timers, wait queues, lists, and rwsems.
- Refers to MTD, eraseblock, summary, xattr, and write-buffer structures declared elsewhere.

## Integration points
- `fs.c` initializes geometry and mount state.
- `erase.c`, `gc.c`, `nodelist.c`, and allocation code update block lists and accounting.
- Compression selection reads `mount_opts`.
- Background GC state and write-buffer delayed work are anchored here.

## Risks
- Almost every mutable field has a specific lock expectation; cross-file edits can easily break accounting or list consistency.
- Size accounting must sum exactly to flash size except during controlled scanning/building phases.
- Optional config fields change structure layout and available behavior, so code must stay guarded consistently.
- Reserved block thresholds directly affect ENOSPC behavior and GC scheduling.

## Test/build signals
- Build all combinations of write-buffer, xattr, and summary support to catch guarded-field misuse.
- Runtime accounting sanity checks from debug builds validate updates to these fields.
- Mount/remount, low-space writes, GC, erase, and bad-block tests exercise the superblock state machine.
