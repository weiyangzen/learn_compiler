# Research: sources/linux/fs/orangefs/file.c

## Purpose
This file implements OrangeFS regular-file operations and the direct I/O bridge to the userspace daemon. It handles read/write iteration, splice reads, mmap setup, page-cache revalidation, fsync, llseek, local locking, close flushing, and shared-buffer I/O submission.

## Important APIs and Data Structures
The public operation table is `orangefs_file_operations`. Important functions include `wait_for_direct_io()`, `orangefs_revalidate_mapping()`, `orangefs_file_read_iter()`, `orangefs_file_write_iter()`, `orangefs_file_splice_read()`, `orangefs_file_mmap_prepare()`, `orangefs_fault()`, `orangefs_file_release()`, `orangefs_fsync()`, `orangefs_file_llseek()`, `orangefs_lock()`, and `orangefs_flush()`. It uses `struct orangefs_write_range` for writeback credentials, `orangefs_stats`, and shared-memory buffer indices from `orangefs-bufmap.c`.

## Control Flow
`wait_for_direct_io()` allocates an `ORANGEFS_VFS_OP_FILE_IO`, reserves a shared buffer slot, copies write data into the mapped buffer, calls `service_operation()`, retries with a fresh buffer if a daemon restart purged the operation, copies read data back to the iov iterator, returns the daemon-reported byte count, and releases the slot and operation. Buffered reads first call `orangefs_revalidate_mapping()` under `i_rwsem`, then use generic file read paths. Writes use generic write iteration after revalidating when extending past current size. mmap installs OrangeFS vm operations after mapping revalidation. fsync flushes page-cache data and sends `ORANGEFS_VFS_OP_FSYNC`. `llseek(SEEK_END)` refreshes size before generic seeking. `flush()` writes dirty pages but intentionally does not send server fsync on close.

## Dependencies
The file depends on `orangefs-kernel.h`, `orangefs-bufmap.h`, page-cache APIs, filemap/splice helpers, mmap vm operations, file locks, shared request service, OrangeFS feature flags, and server-side I/O semantics supplied by the userspace daemon.

## Integration Points
`orangefs_file_operations` is assigned to regular inodes in `inode.c`. Address-space operations in `inode.c` call `wait_for_direct_io()` for page read/writeback and direct I/O. The request-device path services the upcalls, and sysfs statistics expose read/write counters incremented here.

## Risks
The shared-memory I/O path must correctly handle daemon restarts, partial writes under interruption, iov iterator rewinds, and buffer slot release. OrangeFS checks permissions on each server access, so the kernel sometimes sends UID 0 for already-open files to preserve POSIX open-time permission behavior. Page-cache revalidation is timeout-based and can invalidate mappings under concurrent reads. Local locks are only local when `ORANGEFS_OPT_LOCAL_LOCK` is set.

## Test and Build Signals
Build requires file, mmap, splice, page-cache, and OrangeFS buffer-map support. Runtime tests should cover buffered and direct reads/writes, large I/O chunking by buffer size, interrupted writes, daemon restart during I/O, mmap faults and page_mkwrite, fsync behavior, close flush behavior, SEEK_END size refresh, and local-lock mount option behavior.
