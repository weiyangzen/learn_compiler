# Research: sources/linux/include/linux/nfs_iostat.h

## Purpose
Defines NFS per-mount statistics counter identifiers exposed for monitoring client health and throughput.

## Important APIs/Data Structures
`NFS_IOSTAT_VERS` is `"1.1"`. `enum nfs_stat_bytecounters` identifies byte/page counters for normal, direct, server, read/write page, and related traffic. `enum nfs_stat_eventcounters` identifies event counters for inode revalidation, data invalidation, VFS operations, short reads/writes, silly rename, pNFS activity, and related client events.

## Control Flow
NFS client code increments counters at read/write, cache, VFS, and pNFS event sites. Userspace samples cumulative counters over time rather than expecting reset-on-read behavior.

## Dependencies
This header is mostly standalone and provides enum values to NFS statistics code.

## Integration Points
Used by NFS mount stats reporting and external monitoring tools that parse per-mount counters.

## Risks
Counter ordering is user-visible to monitoring tools; inserting or reordering values can break parsers. New byte counters should include units in names as documented.

## Test/Build Signals
Build NFS client stats support. Tests should verify mountstats output format/version, counter increments under normal/direct I/O, and stable ordering for monitoring consumers.
