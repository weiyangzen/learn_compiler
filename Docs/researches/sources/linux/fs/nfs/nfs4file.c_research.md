# Research: sources/linux/fs/nfs/nfs4file.c

## Purpose

This file defines NFSv4 file operations and connects VFS file methods to NFSv4 and NFSv4.2 procedure implementations. It handles open revalidation, flush-on-close behavior, NFSv4.2 server-side copy, sparse seeking, fallocate operations, clone/remap, and server-side-copy helper opens for NFS common SSC support.

## Important APIs and Data Structures

- `nfs4_file_operations` is the exported VFS file-operations table for NFSv4 regular files.
- `nfs4_file_open()` opens cached positive dentries through the NFSv4 open-context path and returns `-EOPENSTALE` when VFS should retry lookup/open.
- `nfs4_file_flush()` flushes dirty pages and checks writeback errors depending on delegation policy.
- Under `CONFIG_NFS_V4_2`, `nfs4_copy_file_range()`, `nfs4_file_llseek()`, `nfs42_fallocate()`, and `nfs42_remap_file_range()` expose NFSv4.2 features to VFS.
- `__nfs42_ssc_open()` and `__nfs42_ssc_close()` create pseudo read files for server-side-copy callbacks and register via `nfs42_ssc_register_ops()`.

## Control Flow

Open flow validates flags, strips create/exclusive flags, builds an NFS open context, handles truncation writeback if `O_TRUNC` is requested, then calls the NFS protocol `open_context()` operation. If the resulting inode differs from the cached dentry or lookup-sensitive errors occur, the dentry is dropped and VFS is asked to retry.

Copy flow first attempts NFSv4.2 offload. Small copies are forced synchronous; inter-server copies call `nfs42_proc_copy_notify()` to obtain source-server information and a copy-notify stateid before calling `nfs42_proc_copy()`. If offload is unsupported or cross-device constraints reject it, the wrapper falls back to `splice_copy_file_range()`.

Fallocate flow validates regular-file mode and supported flags, checks new size, then maps mode to `nfs42_proc_deallocate()`, `nfs42_proc_zero_range()`, or `nfs42_proc_allocate()`. Remap flow rejects dedupe, validates flags and clone block alignment, locks both inodes, flushes and blocks direct I/O on both sides, calls `nfs42_proc_clone()`, and invalidates the destination range.

SSC helper flow creates a pseudo file around a source filehandle, synthesizes an open context and open state, installs the server-supplied stateid, and marks the state as SSC copy state.

## Dependencies

The file depends on generic NFS file operations, delegation logic, fscache, pNFS helpers, VFS splice/remap/fallocate APIs, and NFSv4.2 procedure APIs from `nfs42.h`/`nfs42proc.c`. It also depends on NFS state owner/open-state helpers declared in `nfs4_fs.h`.

## Integration Points

- `nfs42proc.c` provides all NFSv4.2 RPC procedure calls used here.
- `nfs4_fs.h` declares open/lease/state helpers used for open state, setlease, and SSC pseudo-file construction.
- VFS calls enter through `nfs4_file_operations`.
- NFS common server-side-copy code registers and calls the `nfs4_ssc_client_ops` table.

## Risks

Open retry behavior is subtle: returning the wrong error may leave a stale dentry or cause incorrect VFS retry behavior. Copy offload must fall back cleanly without hiding real errors, especially for inter-server copies and partial asynchronous copy completion. Remap/clone must coordinate inode locking, direct I/O blocking, writeback flushing, and page-cache invalidation to avoid stale data. SSC pseudo-files manually synthesize state and must not leak contexts, state owners, or inodes on error paths.

## Test/Build Signals

Build coverage should include both `CONFIG_NFS_V4_2` enabled and disabled to validate the conditional file operations table. Runtime tests should cover NFSv4 open/truncate retry behavior, close/flush with and without delegations, `copy_file_range()` fallback and offload, `SEEK_DATA`/`SEEK_HOLE`, fallocate allocate/punch-hole/zero-range, clone/remap alignment handling, swapfile rejection, and SSC open/close registration.
