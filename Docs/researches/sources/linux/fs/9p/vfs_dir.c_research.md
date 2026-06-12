# Research: sources/linux/fs/9p/vfs_dir.c

## Purpose
Implements 9P directory iteration and shared release handling for files/directories.

## Important APIs/data structures
Important data is `struct p9_rdir` and file operation tables `v9fs_dir_operations` and `v9fs_dir_operations_dotl`. Key functions are `v9fs_dir_readdir`, `v9fs_dir_readdir_dotl`, `v9fs_dir_release`, and helpers for directory buffer allocation/type mapping.

## Control flow
Legacy readdir reads raw stat records with `p9_client_read`, parses `p9_wstat`, emits entries, and advances by record length. Dotl readdir calls `p9_client_readdir`, parses `p9_dirent`, and uses server-provided offsets. Release removes open fids from inode lists, writes dirty regular mappings when needed, drops the fid, and unuses FS-Cache cookies with updated version/size for writers.

## Dependencies
Depends on p9 client directory/read/stat parsing, VFS dir_context, fid private data, inode open-fid lists, filemap writeback, and FS-Cache helpers.

## Integration points
Directory operation tables are selected by inode initialization according to protocol. `v9fs_file_open` from `vfs_file.c` is reused for directory open.

## Risks
Directory buffers are allocated per fid and sized from negotiated msize; parsing errors return EIO. Release is shared with regular files, so writeback and fid cleanup must handle both directories and files correctly.

## Test/build signals
Runtime signals include correct `readdir` output for legacy and dotl mounts, stable offsets, proper fid clunk on close, and cache cookie unuse on final release.
