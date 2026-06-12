# Research: sources/linux/fs/backing-file.c

## Purpose
This file provides common backing-file helpers for stackable filesystems. It opens real underlying files while preserving the user-visible stacked path and forwards read, write, splice, and mmap operations under the backing credentials.

## Important APIs/Data Structures
Exported APIs are `backing_file_open`, `backing_tmpfile_open`, `backing_file_read_iter`, `backing_file_write_iter`, `backing_file_splice_read`, `backing_file_splice_write`, and `backing_file_mmap`. `struct backing_aio` wraps a cloned `kiocb`, original `kiocb`, completion work, write-end callback, and refcount for async I/O.

## Control Flow
Open helpers allocate an empty backing file, attach the user path, and call `vfs_open` or `vfs_tmpfile`. Synchronous read/write operations translate supported IOCB flags to RWF flags and call VFS iter helpers. Asynchronous operations allocate `backing_aio`, clone the kiocb against a referenced backing file, hook completion, and either clean up immediately or wait for `-EIOCBQUEUED` completion. Async write completion is punted to the superblock DIO workqueue so size and mtime updates are serialized.

## Dependencies
It depends on `linux/backing-file.h`, VFS open/read/write/splice/mmap helpers, file credential scoping via `scoped_with_creds`, security checks for backing mmap, DIO completion workqueues, and a slab cache initialized by `fs_initcall`.

## Integration Points
Stackable filesystems such as overlay-style users call these helpers to perform operations on lower files while preserving accounting against the original user file. `struct backing_file_ctx` supplies credentials and callbacks for access and write completion.

## Risks
The main risks are reference lifetime around cloned async kiocbs, preserving original file positions, and making sure write callbacks run exactly once. Direct I/O must be rejected when the backing file cannot support it. Mmap temporarily swaps `vma->vm_file`, so security and accessed callbacks must refer to the correct backing versus user file.

## Test/Build Signals
Build signals include successful export of GPL symbols and creation of `backing_aio_cachep`. Runtime signals include correct sync and async read/write positions, splice writes invoking `file_start_write`/`file_end_write`, mmap passing `security_mmap_backing_file`, and warnings if callers pass files without `FMODE_BACKING`.
