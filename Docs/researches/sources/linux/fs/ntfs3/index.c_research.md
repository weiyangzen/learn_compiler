# Research: sources/linux/fs/ntfs3/index.c

## Purpose
This file implements NTFS index handling for directory entries and metadata indexes such as `$Secure`, `$ObjId`, quota, and reparse indexes. It provides collation-specific lookup plus B-tree-like insertion, deletion, traversal, index buffer allocation, bitmap tracking, validation, and duplicate information updates.

## Important APIs and Data Structures
Public entry points include `indx_init()`, `indx_clear()`, `indx_get_root()`, `indx_read_ra()`, `indx_find()`, `indx_find_sort()`, `indx_find_raw()`, `indx_insert_entry()`, `indx_delete_entry()`, `indx_used_bit()`, `fnd_clear()`, and `indx_update_dup()`. Core structures are `struct ntfs_index`, `struct ntfs_fnd`, `struct indx_node`, `struct INDEX_ROOT`, `struct INDEX_HDR`, `struct INDEX_BUFFER`, `struct NTFS_DE`, and the local `struct bmp_buf`. Comparator functions cover filename collation, unsigned integers, security hashes, and multi-word keys.

## Control Flow
Initialization validates an index root and records block sizing and VBN/VBO conversion parameters. Search starts in the root with `hdr_find_e()`, descends through subnode VBNs with `indx_read()`, and records the path in `struct ntfs_fnd`. Insertion first tries to fit in the root or target buffer; if full, it creates allocation and bitmap attributes if necessary, splits a buffer, promotes a separator entry to the parent, and marks the new index buffer used. Deletion removes leaf entries directly, finds replacement entries for internal nodes, frees child buffers, shrinks trailing allocation when possible, and collapses the tree back to a resident root when it becomes empty.

## Dependencies
The code depends on NTFS attribute lookup/resizing, runlist loading for `$INDEX_ALLOCATION` and `$BITMAP`, buffer-head record I/O helpers, MFT dirty tracking, NTFS name comparison/upcase tables, little-endian bitmap operations, and filesystem bitmap/deallocation helpers. It also relies on `ntfs_fs.h` inline helpers for directory entry layout, VBN storage, header checks, and node lifetime management.

## Integration Points
Directory lookup, create, link, unlink, rename, and readdir paths use the `$I30` index functions. `$Secure` uses `$SII` and `$SDH` indexes for security descriptor lookup and insertion. Reparse and object-id helpers use `$R` and `$O` indexes. `indx_update_dup()` synchronizes duplicated file metadata in parent directory entries after inode changes.

## Risks
Index mutation is sensitive to on-disk layout limits, resident root resizing, and index buffer splitting. Bitmap and allocation attribute updates must stay synchronized with written `INDX` buffers. Search path caches in `struct ntfs_fnd` hold node references and must be cleared on error. Corrupt entry sizes, bad VBNs, invalid collation rules, or malformed bitmap valid sizes can otherwise drive out-of-bounds traversal, lost entries, or leaked index buffers.

## Test and Build Signals
Build coverage requires NTFS3 index, attribute, bitmap, and runlist code. Runtime signals include case-insensitive directory lookup, large directories that force root-to-allocation promotion and buffer splits, deletes that shrink or collapse indexes, sorted and raw enumeration, readdir over nonresident bitmaps, security descriptor lookup in `$SII/$SDH`, object-id and reparse insertion/removal, and fsck/corruption tests for malformed index headers and fixups.
