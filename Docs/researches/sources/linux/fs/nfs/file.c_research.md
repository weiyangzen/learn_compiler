# Research: sources/linux/fs/nfs/file.c

## Purpose
`file.c` implements regular-file VFS operations for the NFS client. It handles open/release, cached and direct reads/writes, mmap preparation and page faults, fsync/flush, folio invalidation/release/laundering, swapfile operations, and POSIX/flock locking.

## Important APIs and Data Structures
The primary exported objects are `nfs_file_operations` and `nfs_file_aops`. Exported functions include `nfs_check_flags()`, `nfs_file_release()`, `nfs_file_llseek()`, `nfs_file_read()`, `nfs_file_splice_read()`, `nfs_file_mmap_prepare()`, `nfs_file_fsync()`, `nfs_truncate_last_folio()`, `nfs_file_write()`, `nfs_lock()`, and `nfs_flock()`.

Important operation tables include `nfs_file_vm_ops` for mmap faults, `nfs_file_aops` for page-cache read/writeback/folio lifecycle/swap hooks, and `nfs_file_operations` for VFS file calls. The implementation uses NFS inode state (`struct nfs_inode`), open contexts, lock contexts, mount flags, writeback error cursors, folios, and generic VFS `kiocb`/`iov_iter` interfaces.

## Control Flow
Open validates unsupported `O_APPEND | O_DIRECT`, calls `nfs_open()`, and enables direct I/O. Release clears the open context and fscache file state. Seeking revalidates file size for `SEEK_END`, `SEEK_DATA`, and `SEEK_HOLE` before delegating to `generic_file_llseek()`.

Cached reads and splice reads call `nfs_start_io_read()`, revalidate the mapping, perform generic file read/splice, account successful bytes, and end read-side NFS I/O. Direct reads are delegated to `nfs_file_direct_read()`. mmap setup calls `generic_file_mmap_prepare()`, installs `nfs_file_vm_ops`, and revalidates the mapping.

Writes first check key expiry, route direct writes to `nfs_file_direct_write()`, reject active swapfile writes, revalidate size for append or extension, clear invalid mapping state, run NFS write-side exclusion, use `generic_perform_write()`, optionally push/wait writes based on mount flags, run `generic_write_sync()`, and surface writeback quota/space/size errors. `nfs_write_begin()` and `nfs_write_end()` handle folio allocation, incompatible write flushing, optional read-modify-write, zeroing of partial folio gaps, and `nfs_update_folio()`.

Fsync loops until writeback, NFS commit, pNFS sync, and redirtied-page counters stabilize. Locking flushes or syncs dirty data before server-side lock changes, uses local locking when mount flags request it, and treats locks as cache-coherency points by zapping/revalidating caches after successful lock acquisition.

## Dependencies
The file depends on VFS file and address-space APIs, folio/page-cache helpers, NFS read/write/commit helpers, direct I/O from `direct.c`, fscache, pNFS, delegation checks, NFS protocol lock operations, generic file locking, swap activation helpers, writeback error tracking, and tracing/statistics. It includes `delegation.h`, `internal.h`, `iostat.h`, `fscache.h`, `pnfs.h`, and `nfstrace.h`.

## Integration Points
`nfs_file_operations` is the VFS entry point for regular NFS files. `nfs_file_aops` plugs into inode mappings and connects page-cache lifecycle events to NFS writeback, readpage, readahead, swap, migration, and fscache release. Direct I/O integrates with `direct.c`; pNFS sync and layout behavior integrate through `pnfs_sync_inode()` and page write paths. Lock operations call protocol-specific `NFS_PROTO(inode)->lock` and optional bounds checks.

## Risks
Cached/direct I/O coherency relies on correct `nfs_start_io_*` exclusion and mapping invalidation. Partial folio writes must zero the right byte ranges when extending files. Fsync must handle redirtied pages without looping forever. Folio release under memory pressure must not block in unsafe GFP contexts. Locking must flush pending writes and invalidate caches at the right times, or clients may observe stale data under server-coordinated locks. `O_APPEND | O_DIRECT` is rejected because NFS lacks atomic append direct writes.

## Test and Build Signals
Build with regular NFS, direct I/O, swap, fscache, and pNFS combinations. Runtime checks include cached read/write, direct read/write fallback, append writes, mmap shared writes, fsync under unstable writes, quota/ENOSPC/EFBIG writeback errors, active swapfile rejection, swap activation on hole-free NFS files, lock/getlk/unlock/flock operations with local-lock mount options, and memory reclaim of dirty/private folios.
