# Research: sources/linux/fs/coda/file.c

## Purpose
This file implements Coda regular-file operations by forwarding I/O to a Venus-provided container file while coordinating access intents, mmap redirection, open/close upcalls, and fsync.

## Important APIs/Data Structures
- `struct coda_vm_ops` wraps host VMA operations with Coda open/close tracking and a refcount.
- `coda_file_operations` exposes llseek, read_iter, write_iter, mmap, open, release, fsync, and splice_read.
- `coda_open()` asks Venus for a host container file and installs `struct coda_file_info`.
- `coda_release()` sends close to Venus, releases the container file, and unwinds mmap mapping state.
- `coda_fsync()` syncs the Coda mapping, host file, and Venus metadata state.

## Control Flow
Read, write, and splice-read issue `venus_access_intent()` before and after the host-file VFS operation. Writes lock the Coda inode around the host write, mirror host size/block values back to the Coda inode, and update ctime/mtime.

`coda_file_mmap()` verifies the host file can be mmapped, sends mmap access intent, allocates wrapper VMA ops, redirects the Coda file/inode mapping to the host mapping under `c_lock`, increments Coda and per-file mmap counters, swaps `vma->vm_file` to the host file, calls `vfs_mmap()`, and then wraps host VMA open/close callbacks so final close restores references.

Open converts flags to Coda flags, calls `venus_open()`, copies append/sync flags to the host file, initializes `coda_file_info`, and stores it in `private_data`. Release calls `venus_close()`, adjusts mmap counts, restores the inode mapping when no mmaps remain, and frees private data.

## Dependencies
The file depends on Coda protocol and Venus APIs from `coda_psdev.h`, private structures and helpers from `coda_linux.h`, internal fsync declaration from `coda_int.h`, VFS read/write/splice/mmap/fsync helpers, file references, inode locks, and refcount APIs.

## Integration Points
`cnode.c` assigns `coda_file_operations` to regular files. Directory operations reuse `coda_open()`, `coda_release()`, and `coda_fsync()`. Venus owns the actual container file and receives open, close, fsync, and access-intent calls.

## Risks
The host container file can outlive Coda dentry state through open files and mmaps, so reference accounting is critical. Mapping redirection rejects concurrent mmaps if Venus changes the container file mapping. Access-intent finish calls are issued even after begin failures, relying on Venus semantics. Release return values are ignored by VFS, so close errors cannot be surfaced there.

## Test/Build Signals
Tests should cover open failure paths, read/write/splice forwarding, inode size updates after writes, mmap success/failure and close refcounting, concurrent mmap with changed host mapping returning `-EBUSY`, fsync for regular/dir/symlink inodes, access-intent unsupported fallback, and release cleanup of private data and mappings.
