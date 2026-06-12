# Research: sources/linux/fs/nfsd/filecache.h

## Purpose
`filecache.h` defines the public interface and object layouts for NFSD's open file cache.

## Important APIs/Data Structures
- `struct nfsd_file_mark` ties an NFSD reference counter to a filesystem notify mark.
- `struct nfsd_file` stores the cached open file, inode key, credentials, namespace, permission mask, lifecycle flags, refcount, fsnotify mark, LRU/GC links, RCU head, birth time, and direct-I/O alignment fields.
- Flags include `NFSD_FILE_HASHED`, `NFSD_FILE_PENDING`, `NFSD_FILE_REFERENCED`, `NFSD_FILE_GC`, and `NFSD_FILE_RECENT`.
- Acquisition APIs distinguish GC-backed regular files, non-GC regular files, already-open files, localio opens, and directories.
- Lifecycle APIs cover global init/shutdown, per-net start/shutdown, purge, per-inode close, per-net disposal, stats, and reference management.

## Control Flow
The header has no independent runtime flow. Callers acquire a referenced `nfsd_file` through one of the acquisition functions, use `nfsd_file_file()` to reach the backing `struct file`, and release with `nfsd_file_put()` or `nfsd_file_put_local()`.

## Dependencies
- `fsnotify_backend.h` for the embedded mark.
- Forward-declared NFSD and kernel types such as `svc_rqst`, `svc_fh`, `svc_cred`, `auth_domain`, `net`, `inode`, and `seq_file`.

## Integration Points
- Included by NFSD VFS, NFSv3 procedures, localio, export/cache teardown, and code that needs to query or close cached open files.
- `nfsd_net` owns per-namespace disposal state referenced by `nfsd_file_net_dispose()`.

## Risks
- The header exposes struct fields used across modules; layout changes need coordination with filecache implementation and localio.
- Flag meanings are bit positions, not masks, so callers must use bitops correctly.
- The `nf_inode` member is a comparison key only and should not be dereferenced.

## Test/Build Signals
- Compile coverage catches signature drift between users and `filecache.c`.
- Runtime coverage comes from NFSv3 read/write/commit, localio opens, stats display, and shutdown purge paths.
