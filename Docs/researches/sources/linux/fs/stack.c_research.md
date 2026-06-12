# Research: sources/linux/fs/stack.c

## Purpose
Provides helper functions for stackable filesystems to copy inode size and attributes from a lower/source inode to an upper/destination inode.

## Important APIs/Data Structures
- `fsstack_copy_inode_size()` copies size and block count with sequence-counter protection around source inode size reads.
- `fsstack_copy_attr_all()` copies owner, mode, times, block count, generation, rdev, flags, version, and selected filesystem-private flags.
- Both functions are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
Size copying loops with `read_seqcount_begin()` and `read_seqcount_retry()` to get a coherent source size/block snapshot, then updates destination size and blocks. Attribute copying assigns the core inode metadata fields and uses helper setters for ctime/mtime/atime and inode version.

## Dependencies
Depends on VFS inode internals, sequence counters, inode timestamp helpers, and inode flag constants. This file is generic VFS support rather than SquashFS-specific.

## Integration Points
Stackable filesystems call these exports when mirroring attributes from lower files. No listed SquashFS file calls them directly, but they belong to the same fs layer subset.

## Risks
Callers must understand which attributes should be mirrored and which should remain upper-filesystem-specific. Incorrect use can expose stale permissions, sizes, or flags. The helpers do not perform locking beyond the source size seqcount loop.

## Test/Build Signals
Build signal is successful GPL export availability. Runtime tests belong to stackable filesystems: compare `stat` output before and after lower inode changes and verify coherent size/block updates under concurrent writes.
