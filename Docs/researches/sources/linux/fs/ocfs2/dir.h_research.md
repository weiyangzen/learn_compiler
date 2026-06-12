# Research: sources/linux/fs/ocfs2/dir.h

## Purpose
`dir.h` declares OCFS2 directory helper types and APIs used by namei, readdir, directory creation, and indexed-directory maintenance code.

## Important APIs/Data Structures
- `struct ocfs2_dx_hinfo` holds the major and minor name hash values used by indexed directories.
- `struct ocfs2_dir_lookup_result` is the central lookup context. It can hold an unindexed leaf buffer and dirent pointer, dx root buffer, dx leaf buffer and entry pointer, hash info, and previous free-list leaf buffer.
- Public helpers cover lookup (`ocfs2_find_entry`, `ocfs2_find_files_on_disk`, `ocfs2_lookup_ino_from_name`), mutation (`ocfs2_delete_entry`, `__ocfs2_add_entry`, `ocfs2_add_entry`, `ocfs2_update_entry`), validation (`ocfs2_check_dir_for_entry`, `ocfs2_empty_dir`), iteration (`ocfs2_readdir`, `ocfs2_dir_foreach`), insert preparation, new directory population, dx truncation, and trailer address calculation.

## Control Flow
- Callers generally call `ocfs2_prepare_dir_for_insert()` to fill `ocfs2_dir_lookup_result`, then call `ocfs2_add_entry()` or `__ocfs2_add_entry()` inside a journal transaction.
- Lookup callers receive buffer-head references in `ocfs2_dir_lookup_result` and must release them with `ocfs2_free_dir_lookup_result()`.
- The inline `ocfs2_add_entry()` wrapper extracts parent directory name data from a dentry and forwards to `__ocfs2_add_entry()`.
- Indexed directory cleanup uses `ocfs2_dx_dir_truncate()` when removing dx state from a directory.

## Dependencies
- Depends on VFS `struct inode`, `struct dentry`, `struct file`, `struct dir_context`, `struct buffer_head`, and journaling `handle_t`.
- Uses OCFS2 on-disk directory and dx structures through pointer fields, leaving full definitions to included OCFS2 headers.
- Requires `struct ocfs2_super` and `struct ocfs2_alloc_context` for allocation-aware directory creation and insertion preparation.

## Integration Points
- Namei operations use this header to perform create/link/unlink/rename directory changes.
- Readdir/file operation code uses `ocfs2_readdir()`.
- Filesystem setup and mkdir paths use `ocfs2_fill_new_dir()`.
- Trailer helpers integrate with metadata ECC and indexed-directory free-space tracking.

## Risks
- `ocfs2_dir_lookup_result` contains raw buffer-head references and interior pointers; stale use after freeing the result can corrupt memory.
- The same result structure represents several directory formats, so callers must not assume all fields are populated.
- `__ocfs2_add_entry()` requires a lookup context prepared by `ocfs2_prepare_dir_for_insert()`; bypassing that can miss allocation, journaling, or dx index reservations.

## Test/Build Signals
- Compile coverage should detect signature drift between `dir.h` and `dir.c`.
- API-level tests should verify lookup result cleanup, add/delete/update sequences, and correct behavior for inline, extent-backed, and indexed directories.
