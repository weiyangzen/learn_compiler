# Research: sources/linux/fs/squashfs/symlink.c

## Purpose
Implements SquashFS symlink page reads. Symlink targets are stored inline in inode-table metadata rather than separate data blocks.

## Important APIs/Data Structures
- `squashfs_symlink_read_folio()` fills a folio with symlink target bytes.
- `squashfs_symlink_aops` supplies the read-folio hook.
- `squashfs_symlink_inode_ops` uses `page_get_link` and xattr listing.

## Control Flow
For nonzero page offsets, the reader skips metadata bytes using `squashfs_read_metadata()`. It then loops over metadata cache entries directly via `squashfs_cache_get()` to copy data into a locally mapped folio, because it wants controlled kmap lifetime. It zero-fills the remainder of the page after the full symlink target is copied and ends the folio read.

## Dependencies
Depends on metadata cache, copy helper, folio local mappings, `page_get_link`, private inode start/offset fields, and optional xattr listing.

## Integration Points
`inode.c` assigns these ops for symlink inode types and stores the inline target metadata location. The VFS uses `page_get_link` to resolve the cached symlink page.

## Risks
Symlink size is validated in `inode.c` to be at most one page; this reader assumes page-sized folio output. Metadata crossing block boundaries must update `block = entry->next_index`. Errors must end folio read as failed.

## Test/Build Signals
`readlink` on short and near-page-size symlinks should return exact targets. Corrupt inline metadata should log read errors and fail the folio read.
