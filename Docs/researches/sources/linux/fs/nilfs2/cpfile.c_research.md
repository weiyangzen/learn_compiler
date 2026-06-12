# Research: sources/linux/fs/nilfs2/cpfile.c

## Purpose
`cpfile.c` manages the NILFS checkpoint metadata file. It creates, finalizes, deletes, enumerates, and mode-switches checkpoint entries, including the linked list of snapshot checkpoints.

## Important APIs/data structures
- `nilfs_cpfile_read_checkpoint()` imports a checkpoint's root counters and ifile inode.
- `nilfs_cpfile_create_checkpoint()` allocates or reuses a checkpoint entry.
- `nilfs_cpfile_finalize_checkpoint()` writes checkpoint counters, timestamps, flags, and ifile bmap state.
- `nilfs_cpfile_delete_checkpoints()` and `nilfs_cpfile_delete_checkpoint()` invalidate checkpoint ranges.
- `nilfs_cpfile_change_cpmode()`, `nilfs_cpfile_is_snapshot()`, and internal set/clear snapshot helpers maintain snapshot mode.
- `nilfs_cpfile_get_cpinfo()` and `nilfs_cpfile_get_stat()` serve ioctl-style queries.

## Control flow
Block/entry helpers translate checkpoint numbers into metadata-file block offsets and in-block offsets. Mutating operations take `NILFS_MDT(cpfile)->mi_sem` for write; readers take it for read. Creation gets the header block, creates the target checkpoint block if needed, clears the invalid flag, updates per-block and header counters, and dirties buffers. Finalization fills the checkpoint entry after the segment/root state is known. Deletion scans blocks, invalidates non-snapshot checkpoints, deletes empty checkpoint blocks, updates header counts, and returns `-EBUSY` if snapshots were encountered. Snapshot conversion splices checkpoint entries into or out of the header-managed snapshot list.

## Dependencies
The file depends on `mdt.c` for metadata block get/find/delete, `nilfs_read_inode_common()` and `nilfs_write_inode_common()` for embedded ifile inode state, `nilfs_bmap_write()` for ifile block maps, and on-disk checkpoint/header definitions from NILFS headers.

## Integration points
`ifile.c` reads an ifile through `nilfs_cpfile_read_checkpoint()`. `ioctl.c` exposes checkpoint deletion, stats, listing, and mode changes. Segment construction finalizes checkpoints. Mount and snapshot logic use checkpoint mode state to enforce writable-current versus read-only snapshot behavior.

## Risks
Snapshot list manipulation touches header, previous, current, and next checkpoint blocks and must keep counts and links consistent across block boundaries. Deleting checkpoint ranges intentionally skips snapshots, so callers must handle `-EBUSY`. The checked source text contains a duplicated function signature line around `nilfs_cpfile_do_get_ssinfo()` and duplicated `ret = -EINVAL` in an error path, which are build/review risks in this subset.

## Test/build signals
Build should catch malformed duplicate declarations. Runtime coverage should include checkpoint creation/finalization, range deletion with and without snapshots, listing checkpoints and snapshots across multiple blocks, snapshot mount protection, and corrupted/missing header or checkpoint block handling.
