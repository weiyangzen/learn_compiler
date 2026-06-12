# Research: sources/linux/fs/ocfs2/symlink.c

## Purpose
This file implements OCFS2 symlink inode operations, especially fast symlink reads where the link target is stored inline in the dinode rather than in allocated data blocks.

## Important APIs and Data Structures
`ocfs2_fast_symlink_read_folio()` is the address-space read callback for fast symlink pages. `ocfs2_fast_symlink_aops` exposes that callback through `.read_folio`. `ocfs2_symlink_inode_operations` wires symlinks to `page_get_link`, OCFS2 getattr/setattr, xattr listing, and fiemap support. The fast symlink data is read from `struct ocfs2_dinode` member `id2.i_symlink`.

## Control Flow
When VFS needs the target of a fast symlink, `page_get_link()` drives a page-cache read using `ocfs2_fast_symlink_aops`. The read callback loads the inode block with `ocfs2_read_inode_block()`, casts the buffer data to a dinode, calculates the inline target length bounded by `ocfs2_fast_symlink_chars()`, copies the string including its terminator into the folio, marks the folio read complete based on status, and releases the buffer head.

## Dependencies
The file depends on VFS inode and address-space operations, folio copy helpers, page symlink helpers, OCFS2 inode block reading, dinode layout, file attribute handling, xattr listing, fiemap, and buffer-head I/O. It includes `cluster/masklog.h` for error logging.

## Integration Points
OCFS2 inode initialization code assigns these operation tables to symlink inodes. `symlink.h` provides the fast-symlink test used elsewhere to decide whether the inline address-space operations apply. Attribute, xattr, and fiemap callbacks integrate symlink inodes with the same metadata paths used by regular files and directories.

## Risks
The fast symlink path assumes the inline target is shorter than a page and bounded by the filesystem-specific fast-symlink capacity. Corrupt or unterminated inline symlink data is bounded by `strnlen()`, but the copied length includes a terminator byte. Errors from reading the inode block must correctly end the folio read as failed. Slow symlink data-block handling is not implemented here, so operation table assignment must distinguish fast and non-fast symlinks correctly.

## Test and Build Signals
Build coverage requires folio APIs, `page_get_link`, OCFS2 inode I/O, xattr, and fiemap symbols. Runtime signals include creating and reading fast symlinks, verifying link targets survive cache eviction and reread, handling corrupt inode-block read failures without leaving locked folios, and confirming getattr/setattr/listxattr/fiemap behavior on symlink inodes.
