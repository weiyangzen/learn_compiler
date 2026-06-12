# Research: sources/linux/fs/freevxfs/vxfs_immed.c

## Purpose
This file implements address-space operations for VxFS "immed" inodes, whose data is stored directly inside the inode rather than in external blocks.

## Important APIs/Data Structures
The exported operation table is `vxfs_immed_aops`. The main helper is `vxfs_immed_read_folio()`, which reads from `VXFS_INO(folio->mapping->host)->vii_immed.vi_immed`.

## Control Flow
When the page cache asks to read a folio for an immed inode, `vxfs_immed_read_folio()` computes the source pointer from the folio position, copies one page per folio page from the in-memory immediate-data array, marks the folio uptodate, and unlocks it.

## Dependencies
Dependencies include folio/page helpers, `memcpy_to_page()`, `VXFS_INO()`, and `struct vxfs_immed` from the inode header.

## Integration Points
`vxfs_inode.c` assigns `vxfs_immed_aops` to regular files and directories with immediate organization, and uses direct `i_link` assignment for immediate symlinks instead of this read_folio path.

## Risks
The immediate data area is only `VXFS_NIMMED` bytes, while the copy loop advances by page size per page. Correctness depends on VFS reads being bounded by inode size and immediate data capacity. Malformed inode sizes could expose out-of-bounds copy risk in this old read-only driver path.

## Test/Build Signals
Build signals include the declared `vxfs_immed_aops` referenced from inode setup. Runtime signals include successful reads of short inline files/directories and immediate symlink resolution.
