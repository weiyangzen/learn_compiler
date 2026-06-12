# Research: sources/linux/fs/debugfs/internal.h

## Purpose
Defines private debugfs structures and cross-file declarations shared by `debugfs/inode.c` and `debugfs/file.c`.

## Important APIs/Data Structures
`struct debugfs_inode_info` embeds `struct inode` and stores one of raw fops, real fops, short fops, or automount callback plus an auxiliary pointer. `DEBUGFS_I()` converts a VFS inode to debugfs private info. `struct debugfs_fsdata` stores real/short fops, active-user refcount/completion, cancellation mutex/list, and method bitmap. Method bits are `HAS_READ`, `HAS_WRITE`, `HAS_LSEEK`, `HAS_POLL`, and `HAS_IOCTL`.

## Control Flow
The header has no runtime control flow. It enables inode creation code to store operation metadata and file proxy code to safely dispatch and drain active file operations.

## Dependencies
Depends on VFS inode/file operation types, debugfs public types such as `debugfs_short_fops` and `debugfs_automount_t`, refcount/completion/mutex/list primitives through included kernel headers, and the fops objects defined in `file.c`.

## Integration Points
`inode.c` allocates `debugfs_inode_info`, fills its union, and installs proxy fops. `file.c` reads the stored operation pointers, lazily allocates `debugfs_fsdata`, and uses method bits for proxy dispatch.

## Risks
The union requires each inode type to set and read the correct member. `debugfs_fsdata` lifetime spans dentry removal and dentry release, so users must respect active-user and cancellation protocols.

## Test/Build Signals
Compile-time signal is successful sharing of proxy fops declarations and `DEBUGFS_I()` conversions between debugfs objects.
