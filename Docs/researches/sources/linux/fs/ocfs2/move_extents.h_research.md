# Research: sources/linux/fs/ocfs2/move_extents.h

## Purpose
Declares the OCFS2 move-extents ioctl helper used by the ioctl dispatcher.

## Important APIs/data structures
- `ocfs2_ioctl_move_extents(struct file *filp, void __user *argp)` handles userspace extent movement and defragmentation requests for a writable file.

## Control flow
This header has no runtime control flow. It exposes a single implementation entry used by `ocfs2_ioctl()` when it receives `OCFS2_IOC_MOVE_EXT`.

## Dependencies
The prototype depends on kernel `struct file` and `__user` pointer annotations supplied by including files.

## Integration points
Included by `ioctl.c` and `move_extents.c`. It links userspace ioctl dispatch to the extent movement implementation without exposing the internal movement context.

## Risks
The declaration must stay synchronized with ioctl dispatch and implementation. Any userspace ABI changes belong in the OCFS2 ioctl structure definitions rather than this thin prototype header.

## Test/build signals
Compile OCFS2 with move-extents support and verify `OCFS2_IOC_MOVE_EXT` dispatch links successfully. Runtime validation comes from defrag and physical move ioctl tests on regular writable files.
