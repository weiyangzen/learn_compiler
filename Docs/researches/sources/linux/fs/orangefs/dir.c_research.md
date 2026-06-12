# Research: sources/linux/fs/orangefs/dir.c

## Purpose
This file implements OrangeFS directory file operations, especially `iterate_shared` for reading directory entries through the userspace daemon. It stores server-returned directory data in linked parts and translates encoded entries into VFS `dir_emit()` calls.

## Important APIs and Data Structures
Key internal structures are `struct orangefs_dir`, which tracks the server token, part list, logical end position, and sticky error, and `struct orangefs_dir_part`, which prefixes each trailer buffer with `next` and `len`. The public operation table is `orangefs_dir_operations`. Important helpers include `do_readdir()`, `parse_readdir()`, `orangefs_dir_more()`, `fill_from_part()`, `orangefs_dir_fill()`, `orangefs_dir_llseek()`, `orangefs_dir_iterate()`, `orangefs_dir_open()`, and `orangefs_dir_release()`.

## Control Flow
Opening a directory allocates private state and initializes the token to `ORANGEFS_ITERATE_START`. Iteration emits `.` and `..`, then uses high bits of `ctx->pos` as a part index and low bits as an offset within that part. When more data is needed, `orangefs_dir_more()` allocates an `ORANGEFS_VFS_OP_READDIR` operation, reserves a readdir index, calls `service_operation()`, handles purged retries, and appends the returned trailer buffer to the part list. `fill_from_part()` parses length-prefixed names, padding, and handles, emits dentries with generated inode numbers, and advances `ctx->pos`. Seeking back near the beginning discards cached parts so later reads can observe changed directory contents. Release frees all trailer-backed parts.

## Dependencies
The file depends on OrangeFS operation allocation/service, readdir index allocation from `orangefs-bufmap.c`, trailer response layout from `downcall.h`, VFS directory iteration APIs, `orangefs_khandle_to_ino()`, and file-locking support for `generic_setlease`.

## Integration Points
`orangefs_dir_operations` is attached to directory inodes in `inode.c`. The userspace daemon supplies encoded directory data as READDIR downcall trailers through `devorangefs-req.c`. Position encoding must remain compatible with userspace seek behavior and VFS `ctx->pos` expectations.

## Risks
Directory data is treated as untrusted daemon input; corrupt lengths, missing NUL terminators, or invalid seeks return `-EIO`. `ctx->pos` encoding caps each part at `1 << 24` bytes and assumes trailer sizes stay within `PART_SIZE`. Purged operations require careful trailer freeing and retry. Cached parts can become stale until seek/reset or file close.

## Test and Build Signals
Build requires OrangeFS readdir protocol structures and directory file operations. Runtime tests should cover small and large directories, seekdir/telldir behavior, daemon restart during readdir, corrupt trailer rejection, buffer-full iteration, directory mutation visibility after seek reset, and cleanup on close.
