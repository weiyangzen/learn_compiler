# Research: sources/linux/fs/exfat/misc.c

## Purpose

`misc.c` provides shared exFAT utility functions: filesystem error handling, timestamp conversion, access-time truncation, checksum calculation, buffer-head dirty/sync helpers, and simple `exfat_chain` initializers.

## Important APIs/data structures

- Public APIs: `__exfat_fs_error()`, `exfat_get_entry_time()`, `exfat_set_entry_time()`, `exfat_truncate_atime()`, `exfat_truncate_inode_atime()`, `exfat_calc_chksum16()`, `exfat_calc_chksum32()`, `exfat_update_bh()`, `exfat_update_bhs()`, `exfat_chain_set()`, and `exfat_chain_dup()`.
- Important data includes `struct exfat_mount_options`, `struct exfat_sb_info`, `struct timespec64`, `struct buffer_head`, and `struct exfat_chain`.

## Control flow

Errors flow through `__exfat_fs_error()`, which optionally logs, then either panics, remounts read-only, or continues based on mount options. Timestamp reads convert exFAT date/time/centisecond/timezone fields to Unix time, applying either encoded timezone or mount/system timezone offset. Timestamp writes encode Unix time back to exFAT fields and currently record UTC-valid offset zero. Buffer update helpers mark buffers uptodate/dirty and optionally synchronously write/wait. Checksum helpers rotate-and-add bytes while skipping fields required by the exFAT checksum rules.

## Dependencies

The file depends on time conversion APIs, buffer-head I/O, block types, superblock flags, and logging macros from `exfat_fs.h`.

## Integration points

Directory and inode code use timestamp and checksum helpers when reading/writing dentries. FAT, bitmap, and dentry-set code use `exfat_update_bh()` and `exfat_update_bhs()` for metadata persistence. Error macros in `exfat_fs.h` expand to `__exfat_fs_error()`. Cluster-chain setup is used throughout allocation, directory, and lookup code.

## Risks

Timezone handling can shift timestamps if mount options differ from on-disk timezone validity. Access time has only two-second resolution. Error policy can change a recoverable metadata issue into panic or read-only remount. Synchronous buffer writes need error propagation; ignoring `exfat_update_bhs()` failures can lose metadata updates.

## Test/build signals

Tests should cover timestamp round trips, atime truncation, directory and boot checksum calculations, sync and async metadata writes, and mount `errors=` behavior. Build signals are straightforward helper symbol references across all exFAT objects.
