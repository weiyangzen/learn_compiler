# Research: sources/linux/fs/nilfs2/dir.c

## Purpose
`dir.c` implements NILFS directory entry layout operations, derived from ext2-style page-cache directory handling. It validates directory pages, iterates entries, finds names, adds/removes links, creates empty directories, and checks emptiness.

## Important APIs/data structures
- `struct nilfs_dir_entry` is manipulated through record-length helpers `nilfs_rec_len_from_disk()` and `nilfs_rec_len_to_disk()`.
- `nilfs_readdir()` backs `iterate_shared`.
- `nilfs_find_entry()`, `nilfs_inode_by_name()`, and `nilfs_dotdot()` support name lookup and parent lookup.
- `nilfs_set_link()`, `nilfs_add_link()`, `nilfs_delete_entry()`, `nilfs_make_empty()`, and `nilfs_empty_dir()` implement directory mutation helpers.
- `nilfs_dir_operations` exports VFS file operations for directories.

## Control flow
Directory pages are read with `read_mapping_folio()` and checked once via `nilfs_check_folio()`, which validates record length, alignment, block boundaries, name length, and private inode numbers. Readdir walks pages from `ctx->pos` and emits live entries. Lookup starts near `i_dir_start_lookup`, scans folios circularly, and caches the last successful folio index. Mutations lock the folio, call `nilfs_prepare_chunk()` to instantiate blocks, edit entries in place, then `nilfs_commit_chunk()` writes back, extends size if needed, marks dirty buffers, and updates timestamps.

## Dependencies
The file depends on VFS folio/pagecache APIs, `nilfs_get_block()` from inode mapping, NILFS page dirty accounting, `nilfs_set_file_dirty()`, `nilfs_mark_inode_dirty()`, and file ioctl/fsync functions declared elsewhere.

## Integration points
Directory inode setup in `inode.c` installs `nilfs_dir_operations` and `nilfs_dir_inode_operations` from other NILFS directory/namei code. Regular file sync and ioctls are shared with `file.c` and `ioctl.c`.

## Risks
Directory parsing must avoid zero-length entries and entries spanning chunk boundaries. The checked source text contains duplicated text in at least one expression around `limit = ... - NILFS_DIR_REC_LEN(1);`, which is a build/review signal. Error paths must release kmap/folio references using the same mapped address expected by `folio_release_kmap()`.

## Test/build signals
Build should validate directory operation prototypes against the kernel VFS. Runtime coverage should include create/link/unlink/rename paths, readdir over holes and corrupt entries, empty-directory checks, large directories spanning pages, and dirsync behavior.
