# Research: sources/linux/fs/coda/cnode.c

## Purpose
This file maps Coda file identifiers (`CodaFid`) to Linux inodes, initializes inode operations by file type, handles special control inode creation, and supports rare fid replacement after disconnected operation conflicts.

## Important APIs/Data Structures
- `coda_iget()` performs `iget5_locked()` lookup/creation by fid-derived hash and fills new inodes from Venus attributes.
- `coda_cnode_make()` fetches attributes from Venus and calls `coda_iget()`.
- `coda_fid_to_inode()` finds an existing inode for a fid.
- `coda_replace_fid()` rehashes an inode from one fid to another.
- `coda_cnode_makectl()` creates the special `.CONTROL` inode.
- `coda_ftoc()` validates and returns `struct coda_file_info` from `file->private_data`.

## Control Flow
`coda_iget()` hashes the fid, calls `iget5_locked()` with fid test/set callbacks, and initializes new inodes by copying Coda attributes and assigning operations for regular files, directories, symlinks, or special files. If an existing inode's type no longer matches the new attributes, it removes the inode from the hash, flags it for purge, drops it, and retries.

`coda_cnode_make()` performs the Venus getattr upcall first because inode attributes come from userspace cache manager state. `coda_replace_fid()` asserts the old fid matches, removes the inode hash, swaps fid and inode number, and reinserts under the new hash.

## Dependencies
The file depends on Coda protocol types from `<linux/coda.h>`, Venus upcalls from `coda_psdev.h`, helper and operation declarations from `coda_linux.h`, page symlink helpers, VFS inode hashing, and special inode initialization.

## Integration Points
Directory lookup and create/mkdir paths in `dir.c` call these constructors. File operations in `file.c` rely on `coda_ftoc()`. The `.CONTROL` lookup path creates an ioctl inode through `coda_cnode_makectl()`. Venus conflict-resolution downcalls can use fid replacement.

## Risks
`coda_replace_fid()` contains an explicit locking concern comment; changing inode hashes in place is delicate. Type changes invalidate existing inodes and force retry. The fid hash is not the full identity, so `iget5_locked()` must use the fid equality callback. The control inode bypasses Venus attributes and must remain isolated to the root `.CONTROL` name.

## Test/Build Signals
Tests should cover lookup of existing and new fids, type-change retry, regular/dir/symlink/special operation assignment, `.CONTROL` lookup, fid replacement after local/global fid conflict, and `coda_ftoc()` validation on open files.
