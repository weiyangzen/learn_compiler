# Research: sources/linux/fs/ntfs/reparse.c

## Purpose
`reparse.c` validates, reads, writes, indexes, and removes NTFS reparse point data. In this subset it primarily supports WSL-style symlinks and special files through `AT_REPARSE_POINT` attributes and `$Extend/$Reparse` index entries.

## Important APIs/Data Structures
- `ntfs_make_symlink()` reads reparse data and configures `ni->target` and file mode for symlink/special-file interpretation.
- `ntfs_reparse_tag_dt_types()` maps a reparse tag to Linux directory-entry `DT_*` type.
- `ntfs_delete_reparse_index()` removes an inode's `$Reparse` index entry and clears reparse flags.
- `ntfs_reparse_set_wsl_symlink()` and `ntfs_reparse_set_wsl_not_symlink()` create WSL symlink and special-file reparse data.
- Internal helpers validate buffers, map tags to mode bits, open `$Extend/$Reparse`, set/remove index entries, and update the attribute value.

Important structures are `struct reparse_point`, local `struct wsl_link_reparse_data`, local `struct reparse_index`, `struct reparse_index_key`, and `struct ntfs_index_context`. `reparse_index_name` is the UTF-16 `$R` index name.

## Control Flow
Validation first checks the reparse buffer size against Microsoft versus non-Microsoft header rules, rejects reserved zero tags, and applies tag-specific checks for WSL symlinks and special files. Reading a symlink loads the full attribute, validates it, extracts the WSL link target for `IO_REPARSE_TAG_LX_SYMLINK`, and clears `FILE_ATTR_REPARSE_POINT` if validation fails.

Writing opens `$Extend/$Reparse`, creates `AT_REPARSE_POINT` if needed on NTFS 3+, sets the inode reparse flag and filename-dirty state, removes any old index entry, overwrites the attribute data, inserts a new index record keyed by tag and file ID, and marks both data and index MFT records dirty. Deletion opens the reparse attribute, removes the index record when possible, clears inode flags, marks filename metadata dirty, and marks the inode dirty.

## Dependencies
This file includes `ntfs.h`, layout/attribute/inode/dir/volume/MFT/index/allocation headers, and `reparse.h`. It depends on attribute read/write/add/remove/open helpers, index lookup/add/remove helpers, MFT dirty marking, Unicode conversion for symlink target creation, and system-file lookup through `$Extend`.

## Integration Points
`namei.c` calls reparse setters when creating Linux symlinks and special files, and calls deletion cleanup when the final link disappears. Directory enumeration can use `ntfs_reparse_tag_dt_types()` for `d_type`. Inode setup can call `ntfs_make_symlink()` to materialize symlink targets.

## Risks
Index and attribute updates can become inconsistent if reparse data is written but index insertion fails; the code attempts removal and logs possible corruption. Validity checks are intentionally strict for WSL tag payloads. Clearing `FILE_ATTR_REPARSE_POINT` on invalid read changes in-memory interpretation and must be matched by durable cleanup on later writes.

## Test/Build Signals
Build signals include tag constants, attribute APIs, and index structure compatibility. Runtime signals should cover creating and reading WSL symlinks, sockets/FIFOs/devices, deleting reparse points, missing `$Reparse`, malformed buffers, index insertion failure, and directory `d_type` reporting.
