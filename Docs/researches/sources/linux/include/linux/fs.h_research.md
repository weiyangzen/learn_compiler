# Research: sources/linux/include/linux/fs.h

## Purpose
This header is the core VFS contract for filesystems, files, inodes, address spaces, file operations, inode operations, filesystem registration, name handling, permissions, writeback, sync, mmap, direct I/O, simple filesystems, and many common helpers.

## Important APIs/Data Structures
- Access and mode flags include `MAY_*`, `FMODE_*`, `ATTR_*`, `IOCB_*`, inode `S_*` flags, filesystem `FS_*` flags, and file-operation `FOP_*` flags.
- `struct iattr`, `struct kiocb`, `struct address_space_operations`, `struct address_space`, `struct inode`, `struct file`, `struct file_operations`, `struct inode_operations`, `struct file_system_type`, `struct filename`, `struct dir_context`, `struct renamedata`, `struct file_ra_state`, `struct offset_ctx`, and transaction/simple-attribute helpers define the major VFS objects.
- Helpers cover inode state bits, inode locking, mapping locking, idmapped uid/gid conversion, timestamps, write-start protection, VFS create/link/unlink/rename, open/truncate/fallocate, statfs/stat, chrdev registration, fsync/writeback, permission checks, direct I/O accounting, simple directory operations, casefold helpers, and `kiocb` flag setup.

## Control Flow
Filesystem drivers register a `file_system_type`, create or locate superblocks, instantiate inodes and dentries, and install `file_operations`/`inode_operations`. Syscalls and in-kernel callers enter through VFS helpers such as open, read/write, getattr/setattr, create/unlink/rename, mmap, fsync, and permission checks. The VFS dispatches to filesystem callbacks while enforcing common locking, idmapping, write-freeze protection, reference counting, module ownership, and dirty/writeback state.

## Dependencies
The header pulls together kernel primitives from device, mount, credential, idmap, page-cache, folio, writeback, locking, notifier, security, block, unicode, and architecture/user-access layers through included or forward-declared types.

## Integration Points
`fs.h` is the shared boundary between individual filesystems, character/block device interfaces, memory management, security modules, fanotify/fsnotify, io_uring, splice, page cache, direct I/O, namespace/mount code, and user-visible file syscalls.

## Risks
This header encodes central ABI and locking contracts. Common pitfalls include unbalanced file/inode references, missing `file_start_write()`/`file_end_write()`, unsafe idmapped ownership updates, incorrect `kiocb` flag validation, conflicting `mmap` and `mmap_prepare` hooks, stale inode state bits, and filesystem callbacks that bypass permission or delegation rules. Many helpers are configuration-dependent and return stubs under disabled features.

## Test/Build Signals
Build signals are broad: filesystem modules, VFS core, MM, block, security, and driver users must compile across config matrices. Runtime signals include LTP/VFS tests, xfstests, lockdep, KASAN/KCSAN, fsnotify/fanotify behavior, freeze/thaw and sync tests, direct-I/O accounting, idmapped mount tests, and filesystem-specific create/rename/read/write/mmap/fsync/stat coverage.
