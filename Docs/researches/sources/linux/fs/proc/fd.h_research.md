# Research: sources/linux/fs/proc/fd.h

## Purpose
`fd.h` declares the proc fd/fdinfo operation tables and helper used by `base.c` and `fd.c`.

## Important APIs/Data Structures
The header declares `proc_fd_operations`, `proc_fd_inode_operations`, `proc_fdinfo_operations`, `proc_fdinfo_inode_operations`, and `proc_fd_permission()`. Its inline helper `proc_fd(struct inode *inode)` returns the stored fd number from `PROC_I(inode)->fd`.

## Control Flow
There is no standalone control flow. The inline helper is used by fd and fdinfo paths after a proc inode has been instantiated and its `struct proc_inode` fd field has been set.

## Dependencies
The header depends on `<linux/fs.h>` and proc inode internals through `PROC_I()`, which are provided to including files by proc internal headers. It also mentions `struct mnt_idmap` through the permission prototype.

## Integration Points
`base.c` includes this header to place fd and fdinfo operations in pid-entry tables. `fd.c` includes it to define the declared symbols and to read the fd value from proc inodes.

## Risks
The helper assumes the inode is a proc inode with a valid fd field. Using it on unrelated proc entries would return meaningless data. Prototype drift between `fd.h`, `fd.c`, and pid-entry table usage would break per-pid fd directory integration.

## Test/Build Signals
Build signals are compile/link validation of fd operation declarations. Runtime signals are indirect through `/proc/<pid>/fd` and `/proc/<pid>/fdinfo` lookup, revalidation, permission, and read behavior.
