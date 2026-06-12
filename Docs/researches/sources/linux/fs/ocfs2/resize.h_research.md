# Research: sources/linux/fs/ocfs2/resize.h

## Purpose
`resize.h` exposes the two OCFS2 online resize entry points implemented in `resize.c`: extending the current last group and adding a new cluster group.

## Important APIs/Data Structures
- `ocfs2_group_extend(struct inode *inode, int new_clusters)`: grows the filesystem within the last existing group by a number of clusters.
- `ocfs2_group_add(struct inode *inode, struct ocfs2_new_group_input *input)`: adds a new group descriptor and links it into the global bitmap.
- `struct ocfs2_new_group_input`: referenced as the input contract for group addition; the structure is defined in OCFS2 on-disk or ioctl headers outside this file.

## Control Flow
The header does not implement control flow. Callers include it to invoke the resize operations after validating user intent and preparing the inode/input arguments. The implementation handles locking, journaling, bitmap metadata mutation, and superblock updates.

## Dependencies
The header depends on prior declarations of `struct inode` and `struct ocfs2_new_group_input` from surrounding OCFS2/kernel includes. It has a conventional include guard and no additional includes.

## Integration Points
- Used by OCFS2 ioctl or management paths that request online resize.
- Serves as the compile-time contract between resize callers and `resize.c`.

## Risks
- The minimal header gives no caller-side documentation about required inode type or locking state, so callers must follow the implementation's expectations.
- Misprepared `ocfs2_new_group_input` values are rejected by `resize.c`, but callers still need to pass a valid pointer and filesystem inode context.

## Test/Build Signals
- Build failures here would indicate signature mismatches between resize callers and `resize.c`.
- Integration tests should verify both declarations are reachable from the resize ioctl path and that invalid inputs fail in the implementation rather than at call setup.
