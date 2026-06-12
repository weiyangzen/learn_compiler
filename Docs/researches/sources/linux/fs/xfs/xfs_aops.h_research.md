# Research: sources/linux/fs/xfs/xfs_aops.h

## Purpose
`xfs_aops.h` exports XFS address-space operation tables and the small set of writeback completion helpers needed by other XFS code.

## Important APIs/Data Structures
- `xfs_address_space_operations` is the normal page-cache operations table.
- `xfs_dax_aops` is the DAX operations table.
- `xfs_setfilesize` updates on-disk file size after completed writeback.
- `xfs_end_bio` is the bio completion hook that queues iomap ioends for XFS completion work.

## Control Flow
The header only declares externally visible entry points. Callers bind these function pointers to VFS mappings or use `xfs_end_bio` as an I/O completion callback.

## Dependencies
It depends on `struct address_space_operations`, `struct xfs_inode`, `xfs_off_t`, and `struct bio`.

## Integration Points
Inode setup code uses the operation tables. Iomap and buffer/writeback code can use `xfs_end_bio` to route completions into XFS's deferred completion machinery.

## Risks
The declarations are small but high impact: signature drift against `xfs_aops.c` or VFS/iomap callback signatures would break mounting or I/O paths.

## Test/Build Signals
Build coverage should include page-cache and DAX configurations. Runtime signals are successful read, readahead, writeback, and swap activation paths on XFS files.
