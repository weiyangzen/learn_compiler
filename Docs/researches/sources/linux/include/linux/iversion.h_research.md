# Research: sources/linux/include/linux/iversion.h

## Purpose
`iversion.h` defines the VFS inode change-attribute helpers around `inode->i_version`. It documents the NFSv4/knfsd coherency contract: observers see a 64-bit value that should not decrease and should appear changed after visible inode data or metadata changes.

## Important APIs and Data Structures
The core representation is an `atomic64_t` inside `struct inode`, with the low bit used as `I_VERSION_QUERIED` and increments occurring in units of `I_VERSION_INCREMENT`. Public helpers include `inode_set_iversion_raw()`, `inode_peek_iversion_raw()`, `inode_set_max_iversion_raw()`, `inode_set_iversion()`, `inode_set_iversion_queried()`, `inode_inc_iversion()`, `inode_inc_iversion_raw()`, `inode_peek_iversion()`, `inode_query_iversion()`, and equality helpers for raw and shifted values.

## Control Flow
Filesystems initialize or load values with the set helpers, query without marking via `inode_peek_iversion()`, and query-for-cache-coherency via the external `inode_query_iversion()`. `inode_maybe_inc_iversion()` is the out-of-line update path; `inode_inc_iversion()` forces the observable value to change by passing `force=true`.

## Dependencies
The header depends on `linux/fs.h`, atomic64 operations, `struct inode`, and `struct timespec64`. It assumes users understand `SB_I_VERSION`/`IS_I_VERSION` policy from the VFS.

## Integration Points
Kernel-managed local filesystems use shifted helpers and the queried bit. Self-managed filesystems such as NFS/AFS/Ceph can store opaque server-provided values through raw helpers. IMA and NFS cache coherency depend on the observer-facing semantics.

## Risks
Updating `i_version` before the corresponding data is visible can create stale cache decisions. Persisted values loaded without `inode_set_iversion_queried()` can be reused after crash recovery. Comparing raw values with non-raw values is a contract mismatch.

## Test/Build Signals
Build coverage comes from VFS and filesystem users of `inode_query_iversion()` and `inode_maybe_inc_iversion()`. Runtime signals include NFSv4 change-attribute correctness, IMA cache behavior, and filesystem tests around ctime/i_version updates, crash recovery, and namespace operations.
