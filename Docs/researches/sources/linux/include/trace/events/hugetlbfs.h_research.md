# Research: sources/linux/include/trace/events/hugetlbfs.h

## Purpose
`hugetlbfs.h` defines hugetlbfs tracepoints for inode allocation/free/eviction plus setattr and fallocate operations.

## Important APIs/data structures
- `TRACE_SYSTEM` is `hugetlbfs`.
- Trace events: `hugetlbfs_alloc_inode`, `hugetlbfs_setattr`, `hugetlbfs_fallocate`, `hugetlbfs_evict_inode`, `hugetlbfs_free_inode`
- Event classes/templates: `hugetlbfs__inode`
- Payloads include inode number, directory inode, device, mode, size, block count, link count, seals, offset, length, and mode.

## Control flow
hugetlbfs emits allocation at inode creation, common inode events for eviction/free, and operation-specific events for metadata changes and fallocate.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; payloads are derived from VFS inode and hugetlbfs operation arguments.

## Integration points
Helps trace hugetlbfs file lifecycle and allocation behavior through VFS and huge page filesystem operations.

## Risks
Device/inode identifiers are necessary to correlate events; fallocate/setattr semantics depend on VFS flags not fully decoded by this header.

## Test/build signals
Build signal is VFS/hugetlbfs tracepoint prototype matching; runtime signal is `events/hugetlbfs/*` during hugetlbfs file operations.
