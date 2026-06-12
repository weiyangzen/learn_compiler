# Research: sources/linux/fs/read_write.c

## Purpose
`read_write.c` implements core VFS read, write, seek, vector I/O, sendfile, copy-file-range, and generic write-check helpers. It is a central syscall and helper layer between file descriptors, file operation methods, security/fsnotify hooks, accounting, and filesystem implementations.

## Important APIs/data structures
Key exported helpers include `generic_ro_fops`, `vfs_setpos`, `generic_file_llseek_size`, `generic_llseek_cookie`, `generic_file_llseek`, `fixed_size_llseek`, `noop_llseek`, `default_llseek`, `vfs_llseek`, `rw_verify_area`, `kernel_read`, `kernel_write`, `__kernel_write`, `vfs_iocb_iter_read`, `vfs_iter_read`, `vfs_iocb_iter_write`, `vfs_iter_write`, `vfs_copy_file_range`, `generic_write_check_limits`, `generic_write_checks_count`, `generic_write_checks`, `generic_file_rw_checks`, and `generic_atomic_write_valid`. Syscall entry points include `read`, `write`, `pread64`, `pwrite64`, `readv`, `writev`, `preadv*`, `pwritev*`, `sendfile*`, and `copy_file_range`.

## Control flow
Seek helpers validate offsets, handle `SEEK_DATA`/`SEEK_HOLE`, and update `f_pos` with the required locking. Read/write syscalls acquire an fd, snapshot or use explicit positions, run mode/access/security/fsnotify checks through `rw_verify_area`, clamp to `MAX_RW_COUNT`, dispatch to legacy or iterator file operations, update `f_pos`, send fsnotify events, and update task I/O accounting. Vector I/O imports iovecs, builds `iov_iter`, and chooses iterator methods or legacy loops. Sendfile verifies both files and splices directly to a file or pipe. Copy-file-range validates file types, limits, offsets, overlap, and filesystem compatibility, then tries filesystem copy, clone/remap on same superblock, or splice fallback.

## Dependencies
The file depends on fd management, file operation tables, security hooks, fsnotify, uaccess, iov_iter import, splice, mount write protection, rlimit handling, task accounting, compat syscall definitions, and generic filesystem helpers.

## Integration points
Nearly every filesystem integrates through file operation callbacks used here: `read`, `write`, `read_iter`, `write_iter`, `llseek`, `copy_file_range`, and `remap_file_range`. Other kernel code calls `kernel_read`/`kernel_write` and iterator helpers. `remap_range.c` shares generic copy/clone checks through `generic_file_rw_checks` and `generic_write_check_limits`.

## Risks
This file carries syscall ABI and compatibility risk. Position handling for streams, `SEEK_CUR`, vector positioned I/O, and compat high/low offsets must remain exact. Write paths must bracket modifications with write protection and fsnotify/accounting. Copy and splice fallback behavior is sensitive to cross-superblock restrictions, overlapping ranges, immutable/swapfile checks, append mode, and partial returns.

## Test/build signals
Runtime signals include LTP-style read/write/lseek/readv/writev/preadv2/pwritev2/sendfile/copy_file_range coverage, compat syscall tests, rlimit `SIGXFSZ`, `O_APPEND`, stream fd behavior, nonblocking splice paths, and filesystem-specific copy/clone fallback tests. Build signals are exported-symbol consumers across core VFS and filesystems.
