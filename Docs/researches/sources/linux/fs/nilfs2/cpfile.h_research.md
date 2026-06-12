# Research: sources/linux/fs/nilfs2/cpfile.h

## Purpose
`cpfile.h` declares the checkpoint-file API used by mount, ifile loading, ioctl handling, and segment/checkpoint construction.

## Important APIs/data structures
- `nilfs_cpfile_read_checkpoint()` reads a checkpoint into a `nilfs_root` and ifile inode.
- `nilfs_cpfile_create_checkpoint()` and `nilfs_cpfile_finalize_checkpoint()` create and complete checkpoint records.
- `nilfs_cpfile_delete_checkpoints()` and `nilfs_cpfile_delete_checkpoint()` remove checkpoint records.
- `nilfs_cpfile_change_cpmode()` and `nilfs_cpfile_is_snapshot()` manage snapshot state.
- `nilfs_cpfile_get_stat()` and `nilfs_cpfile_get_cpinfo()` provide user-visible metadata.
- `nilfs_cpfile_read()` instantiates the cpfile inode from an on-disk inode.

## Control flow
The API separates allocation of a checkpoint entry from finalization because checkpoint state is completed after log construction has current root, counter, and timestamp values. Query APIs accept caller-provided buffers and item sizes so ioctl wrappers can handle ABI structures.

## Dependencies
The header imports Linux inode/buffer types and NILFS API/on-disk structures, especially `struct nilfs_cpstat`, `struct nilfs_inode`, and `struct nilfs_checkpoint`.

## Integration points
`ifile.c`, `inode.c`, `ioctl.c`, and segment/checkpoint code rely on this header to access checkpoint metadata. It is part of the metadata-file family alongside DAT, sufile, and ifile interfaces.

## Risks
Callers must pass valid checkpoint numbers: checkpoint zero is invalid, and the current checkpoint boundary is enforced in the implementation. Snapshot mode changes can fail with `-EBUSY` when a snapshot is mounted.

## Test/build signals
Compile coverage should verify ABI structure types and function prototypes against callers. Runtime signals include successful mount from checkpoint, listing with `GET_CPINFO`, deletion via ioctl, and snapshot mode transitions.
