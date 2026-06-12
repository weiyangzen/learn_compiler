# Research: sources/linux/fs/udf/dir.c

## Purpose
`dir.c` implements UDF directory file operations, primarily `readdir`. It bridges VFS directory iteration with the lower-level UDF file-identifier iterator implemented in `directory.c`.

## Important APIs/Data Structures
- Main operation: `udf_readdir`.
- File lifecycle helpers: `udf_dir_open`, `udf_dir_release`, and `udf_dir_llseek`.
- Exported operations table: `udf_dir_operations`.
- Data used: `struct dir_context`, `struct udf_fileident_iter`, `struct fileIdentDesc`, `struct kernel_lb_addr`, inode i_version stored in `file->private_data`, and UDF mount flags controlling hidden/deleted entry visibility.

## Control Flow
On first entry, `udf_readdir` emits `"."` and stores a synthetic position. UDF encodes directory positions as `(byte_offset >> 2) + 1`, so the function converts `ctx->pos` back to byte offset. If the directory i_version changed since the last read or lseek adjusted position, it rescans from the beginning to validate that the requested offset is an entry boundary. It then initializes a `udf_fileident_iter`, skips entries before the requested offset, filters deleted and hidden entries unless mount flags request them, emits `".."` for parent entries, converts UDF names through `udf_get_filename`, resolves the target block, and calls `dir_emit`.

Open allocates a `u64` cookie for the remembered directory version. Release frees it. `llseek` delegates to `generic_llseek_cookie` so seeks keep the cookie logic consistent.

## Dependencies
This file depends on `udfdecl.h`, UDF inode/superblock helpers, VFS directory APIs, file locking and memory allocation helpers, filename conversion, file-identifier iteration, and UDF ioctl/fsync functions exported by file handling code.

## Integration Points
- `inode.c` assigns `udf_dir_operations` to directory inodes during inode read.
- `directory.c` supplies `udf_fiiter_init`, `udf_fiiter_advance`, and `udf_fiiter_release`.
- `file.c` supplies `udf_ioctl` and `udf_fsync`, reused by directories.
- Mount flags `UDF_FLAG_UNDELETE` and `UDF_FLAG_UNHIDE` alter visible entries.

## Risks
- Directory position encoding loses the bottom two bits; iterator positions must remain 4-byte aligned.
- If i_version tracking is wrong, readdir could resume from the middle of an entry after directory mutation.
- Name conversion failures are silently skipped; malformed names can hide otherwise valid entries from userspace.
- `file->private_data` must be allocated on open; all readdir paths assume it points to a valid `u64`.

## Test/Build Signals
- Tests should cover repeated readdir calls, lseek within directories, directory mutation during iteration, hidden/deleted mount flags, parent entries, and malformed filename entries.
- Build signals include successful linkage with `directory.o`, `file.o`, and inode code that references `udf_dir_operations`.
