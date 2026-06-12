# Research: sources/linux/fs/exportfs/expfs.c

## Purpose
This file implements generic filesystem export support: encoding inodes/dentries into file-handle fragments and decoding file handles back into dentries for NFS/export users. It also provides default name lookup by scanning a parent directory and reconnects disconnected dentries to the dcache tree when subtree checking or caller acceptability rules require a connected path.

## Important APIs/Data Structures
- `exportfs_encode_inode_fh()` and `exportfs_encode_fh()` encode file handles through filesystem `export_operations` or the generic inode64+generation fallback for FID-only users.
- `exportfs_decode_fh_raw()` decodes a raw file handle with flags and caller-provided acceptability checks, handling directories and non-directories differently.
- `exportfs_decode_fh()` wraps raw decode and normalizes most errors to `-ESTALE` for traditional callers.
- `struct getdents_callback` stores a `dir_context`, target inode number, output name buffer, and scan state for default parent-directory scanning.
- `reconnect_path()`, `reconnect_one()`, `dentry_connected()`, and `clear_disconnected()` manage dentries marked `DCACHE_DISCONNECTED`.

## Control Flow
Encoding validates that the filesystem can provide the requested file-handle semantics. If only a non-decodeable FID is requested and no export operations exist, `exportfs_encode_ino64_fid()` stores inode number and generation. Otherwise `nop->encode_fh()` is used, optionally with a parent inode for connectable non-directory handles.

Decoding starts by validating `fileid_type`, checking that decode operations exist, and calling `fh_to_dentry()`. If no acceptability callback is supplied, the decoded dentry is returned even if disconnected. For directories, a disconnected dentry is reconnected all the way to the mount root before acceptability is checked. For non-directories, the code first tries acceptable aliases, then decodes and reconnects the parent via `fh_to_parent()`, finds the child name in that parent, looks up the connected child dentry, verifies the inode match, and rechecks acceptable aliases.

Default name resolution in `get_name()` obtains the child's inode number via `vfs_getattr_nosec()`, opens the parent directory, and repeatedly calls `iterate_dir()` with `filldir_one()` until a matching non-dot entry is found or the directory stops making progress.

## Dependencies
The file depends on Linux VFS, dcache, mount, directory iteration, credential, name lookup, and exportfs APIs. It relies on filesystem-provided `struct export_operations` callbacks: `encode_fh`, `fh_to_dentry`, `fh_to_parent`, `get_parent`, and optional `get_name`. It uses common dcache helpers such as alias iteration, `dget_parent()`, `lookup_one_unlocked()`, and `d_splice`-related semantics indirectly through returned dentries.

## Integration Points
- NFSD and other export users call the exported GPL symbols to convert between object references and persistent file handles.
- Filesystems integrate by installing `s_export_op` in their superblock.
- Directory iteration integration allows a generic `get_name()` fallback for filesystems that do not provide a custom parent-to-child-name operation.
- Subtree checking integrates through the caller-supplied `acceptable()` callback and context pointer.

## Risks
- Reconnection is race-prone by design: concurrent rename or removal can make `get_parent()`/`get_name()` observations stale. The code mitigates this by rechecking connectivity, inode identity, and acceptability, but stale handles can still correctly fail with `-ESTALE`.
- The generic name fallback scans directories and can be expensive for large directories.
- File-handle type validation rejects user flag bits, and unexpected filesystem-provided types are warned and rejected; filesystem bugs here can break export compatibility.
- Reference counting is delicate: decoded dentries, aliases, parent dentries, opened files, and temporary lookup results must be released on every error path.

## Test/Build Signals
- Build requires `CONFIG_EXPORTFS` via the Makefile.
- Functional tests should cover encoding/decoding directories, regular files, connectable handles, FID-only handles, stale handles, subtree acceptability failures, and filesystems with and without custom `get_name`.
- Race-oriented tests should exercise rename/unlink during handle decode and verify either a connected correct dentry or `-ESTALE`.
- Debug signals use `pr_debug()` through `dprintk()` for parent/name lookup and reconnect failures.
