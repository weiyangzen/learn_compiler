# Research: sources/linux/fs/ext4/mmp.c

## Purpose

`mmp.c` implements ext4 multi-mount protection. MMP uses a dedicated on-disk block containing a magic value, sequence number, timestamp, nodename, device name, update interval, and optional checksum. On mount, ext4 verifies that no other node is actively updating the MMP block; while mounted, a kernel thread periodically writes new sequence values so other nodes can detect the active mount.

The file provides startup protection through `ext4_multi_mount_protect()`, periodic updates through the `kmmpd` thread, shutdown through `ext4_stop_mmpd()`, checksum helpers, and diagnostic dumping through `__dump_mmp_msg()`.

## Important APIs and Data Structures

- `ext4_mmp_csum()`, `ext4_mmp_csum_verify()`, and `ext4_mmp_csum_set()`: compute, verify, and write MMP checksums when metadata checksums are enabled.
- `write_mmp_block_thawed()`: writes the MMP buffer synchronously with metadata and priority flags.
- `write_mmp_block()`: wraps MMP writes in superblock freeze protection so a frozen filesystem does not get dirty buffers.
- `read_mmp_block()`: forces a disk read of the MMP block, verifies `EXT4_MMP_MAGIC`, verifies checksum when enabled, and returns a live buffer head.
- `__dump_mmp_msg()`: prints admin-facing details from the MMP block, including last update time, node, and device.
- `kmmpd(void *data)`: kernel thread that periodically updates the MMP sequence, timestamp, nodename, and check interval, and verifies the block if an update took too long.
- `ext4_stop_mmpd(struct ext4_sb_info *sbi)`: stops `kmmpd`, releases the MMP buffer, and clears the task pointer.
- `mmp_new_seq()`: chooses a random sequence no greater than `EXT4_MMP_SEQ_MAX`.
- `ext4_multi_mount_protect(struct super_block *sb, ext4_fsblk_t mmp_block)`: public mount-time protection entry.

The central on-disk structure is `struct mmp_struct`, defined in ext4 headers and accessed through the buffer head's `b_data`.

## Control Flow

`ext4_multi_mount_protect()` starts by validating that the configured MMP block lies inside the filesystem data range. It reads the MMP block from disk, enforces the minimum check interval, and may use the larger interval stored in the MMP block. If the sequence is `EXT4_MMP_SEQ_CLEAN`, it skips the initial active-mount wait. If the sequence is `EXT4_MMP_SEQ_FSCK`, it reports that fsck is running and fails with `-EBUSY`. Otherwise it waits long enough for an active writer to change the sequence, rereads the block, and fails with `-EBUSY` if the sequence changed.

After the first check, the mount path writes a new random sequence to the MMP block using `write_mmp_block_thawed()`, waits again, rereads the block, and verifies that the sequence remains unchanged. If it changed, another node is active and mount fails. If it remains unchanged, ext4 stores the buffer in `s_mmp_bh`, records the backing device name in the MMP structure, and starts `kmmpd`.

`kmmpd()` initializes timestamp, nodename, and check interval, then loops until stopped or emergency state. Each iteration verifies that the MMP feature is still enabled, increments/wraps the sequence, writes the MMP block, rate-limits write error reports, sleeps for the update interval minus write time, and checks whether too much time elapsed. If an update interval overrun occurs, it rereads the MMP block and compares sequence and nodename. A mismatch indicates probable multiple mount; it dumps diagnostics, reports an ext4 error, and exits toward the stop-wait path. During clean shutdown, it writes `EXT4_MMP_SEQ_CLEAN` and the current time before waiting for `kthread_stop()`.

`ext4_stop_mmpd()` is the unmount-side cleanup. It stops the thread, releases the stored MMP buffer head, and clears `s_mmp_tsk`.

## Dependencies

The file depends on VFS superblocks, random number generation, buffer heads, UTS nodename access, kthreads, ext4 checksum helpers, metadata checksum feature checks, block device naming, jiffies/scheduler timing, freeze protection, and ext4 error/warning reporting.

I/O uses `sb_getblk()`, `ext4_read_bh()`, `submit_bh()`, `wait_on_buffer()`, and buffer-head reference management. Timing uses `ktime_get_real_seconds()`, `schedule_timeout_interruptible()`, and HZ-based interval calculations.

## Integration Points

Mount code calls `ext4_multi_mount_protect()` when the MMP feature is enabled. Superblock state holds `s_mmp_bh` and `s_mmp_tsk` for the lifetime of the mounted filesystem. Unmount calls `ext4_stop_mmpd()`. Error handling integrates with `ext4_error_err()`, `ext4_warning()`, and `dump_mmp_msg()`/`__dump_mmp_msg()` to make active-node diagnostics visible.

The checksum helpers integrate with the ext4 metadata checksum feature and use the superblock checksum seed. Freeze integration matters because periodic MMP writes should not dirty frozen filesystem state. Mount/remount uses the thawed writer directly because the mount path is already protected by `s_umount` and does not want freeze lockdep issues.

## Risks

- Timing is safety-critical. Too short a wait can allow two nodes to mount; too long a wait harms availability. The code combines superblock update interval, MMP block check interval, minimum/maximum clamps, and write-duration-derived adjustments.
- `read_mmp_block()` deliberately clears uptodate state and forces disk I/O. Replacing it with cached reads would weaken the active-mount check.
- The `kmmpd` overrun check compares both sequence and nodename. Incorrect string handling or stale buffers could cause false positives or missed active mounts.
- Write failures are rate-limited but not ignored for safety. Persistent MMP write failure can push the filesystem into ext4 error handling.
- Freeze protection differs between `write_mmp_block()` and `write_mmp_block_thawed()`. Calling the wrong helper from mount, remount, or thread context can trigger lockdep problems or dirty frozen filesystems.
- Checksums are conditional on metadata checksum support. Any change to `struct mmp_struct` layout must preserve the checksum offset behavior.

## Test and Build Signals

Build signals include dependencies on kthread APIs, buffer-head I/O, ext4 checksum helpers, and scoped superblock write guards. Runtime tests should cover clean MMP mount/unmount, mount rejection when the sequence changes during the wait window, rejection of `EXT4_MMP_SEQ_FSCK`, invalid MMP block numbers, bad magic, bad checksum, interrupted startup waits, and simulated slow or failed writes in `kmmpd`.

Operational signals are ext4 warnings/errors that include MMP failure details, the clean sequence written on unmount, and `s_mmp_tsk`/`s_mmp_bh` lifecycle cleanup through `ext4_stop_mmpd()`.
