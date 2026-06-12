# Research: sources/linux/fs/hfs/hfs.h

## Purpose
Provides the minimal HFS-private wrapper around shared HFS raw/common definitions and declares the directory iterator tracking structure.

## Important APIs/Data Structures
Includes `<linux/hfs_common.h>`, which supplies HFS on-disk constants and record layouts. Defines `struct hfs_readdir_data` with a list node, file pointer, and `struct hfs_cat_key` snapshot used to maintain `readdir` positions while catalog records are deleted.

## Control Flow
No executable control flow. The structure declared here is allocated in `dir.c` when a directory iteration stops early and is consulted by `catalog.c` during deletions to decrement affected file positions.

## Dependencies
Depends on Linux list and file types through included headers and on `hfs_common.h` for `struct hfs_cat_key`.

## Integration Points
Included by `hfs_fs.h`, making the readdir-data type visible to HFS directory and catalog code. It is part of the coupling between VFS file iteration state and catalog B-tree mutations.

## Risks
Because open directory state is maintained outside the B-tree, missing list cleanup on release would leave stale file pointers. The actual locking protocol is implemented in `dir.c`/`catalog.c`, not enforced here.

## Test/Build Signals
Compile success confirms common HFS raw definitions are visible. Runtime signals are stable `readdir` offsets across concurrent unlink operations.
