# Research: sources/linux/fs/bfs/bfs.h

## Purpose
This header defines BFS in-core private state and declares shared operations across the BFS implementation files.

## Important APIs/Data Structures
Important structures are `struct bfs_sb_info` for free block/inode accounting, last file end block, inode bitmap, and `bfs_lock`, and `struct bfs_inode_info` for disk inode number, start/end blocks, metadata buffer tracking, and embedded VFS inode. Inline helpers are `BFS_SB` and `BFS_I`.

## Control Flow
There is no standalone control flow. The inline helpers expose private state from public VFS objects, while declarations connect inode, file, and directory operations.

## Dependencies
It includes `linux/bfs_fs.h` for on-disk BFS constants and structures, uses Linux bitmap and mutex definitions through kernel includes, and relies on mapping metadata buffer helpers.

## Integration Points
`inode.c`, `file.c`, and `dir.c` include this header. It declares `bfs_iget`, `bfs_dump_imap`, `bfs_file_operations`, `bfs_aops`, `bfs_dir_operations`, and inode operation tables.

## Risks
`BFS_MAX_LASTI` captures a practical inode limit nuance; mismatches with mkfs behavior can leave an impossible-to-fill filesystem. Shared state is protected by `bfs_lock`, so callers must respect the locking convention.

## Test/Build Signals
Build signals are consistent prototypes across the three BFS source files. Runtime signals include correct bitmap accounting, block accounting, and metadata buffer syncing.
