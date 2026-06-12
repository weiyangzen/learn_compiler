# Research: sources/linux/fs/smb/client/dir.c

## Purpose
`dir.c` implements CIFS/SMB VFS operations that revolve around dentries and path-based directory/file creation. It builds server paths from dentries, validates names, handles atomic create/open, create, mknod, lookup, dentry revalidation, case-insensitive hashing/comparison, temporary file creation, and silly-rename path generation.

## Important APIs and Data Structures
- Path builders: `cifs_build_path_to_root()`, `build_path_from_dentry()`, `__build_path_from_dentry_optional_prefix()`, and `build_path_from_dentry_optional_prefix()`.
- Create/open helpers: `__cifs_do_create()`, `cifs_do_create()`, `cifs_atomic_open()`, and `cifs_create()`.
- Other inode/dentry APIs: `cifs_mknod()`, `cifs_lookup()`, `cifs_tmpfile()`, and `cifs_silly_fullpath()`.
- Dentry ops: `cifs_dentry_ops` and `cifs_ci_dentry_ops`.
- Case-insensitive helpers: `cifs_ci_hash()` and `cifs_ci_compare()`.
- Core data: `struct cifs_sb_info`, `struct cifs_tcon`, `struct tcon_link`, `struct cifs_fid`, `struct cifs_open_info_data`, `struct cifs_pending_open`, `struct cached_fid`, and `struct cifsFileInfo`.

## Control Flow
Path building begins from VFS dentries and combines raw dentry paths with mount prepaths, DFS tree prefixes, configured separators, and POSIX-path settings. `check_name()` rejects components that exceed the server's maximum component length or contain backslash when POSIX paths are not enabled.

Create operations funnel into `__cifs_do_create()`. It first tries legacy POSIX open when available, falls back to dialect `server->ops->open`, computes desired access/disposition/create options from `oflags` and mode, optionally uses a cached parent directory lease key, and then queries inode information. On success it returns an inode and open fid; on failure it closes the fid and drops the inode.

`cifs_atomic_open()` handles VFS atomic lookup/create/open. Non-create opens defer to lookup. Create paths acquire the current user's tcon through `cifs_sb_tlink()`, create/open the file, splice or instantiate the dentry, finish the VFS open, select direct-I/O operations if needed, create `cifsFileInfo`, and activate fscache use. `cifs_create()` uses the same create helper but closes the fid immediately after instantiating the inode.

`cifs_lookup()` validates names, builds a full path, uses cached directory state for negative dentries when safe, then queries inode info through POSIX, Unix, or normal CIFS paths. It updates parental timestamps on success and negative dentry time on `-ENOENT`.

`cifs_d_revalidate()` forces positive dentry revalidation when requested, handles stale/deleted errors, marks DFS automount dentries when refreshed attributes reveal them, and validates negative dentries using cached directory listings or timeout rules. `cifs_tmpfile()` creates an SMB2+ hidden temporary file with delete-on-close semantics and updates the unhashed dentry. `cifs_silly_fullpath()` finds a unique silly-rename name under the parent.

## Dependencies
The file depends on VFS path/dentry/inode/file APIs, CIFS core headers, `fs_context.h`, `fscache.h`, and `cached_dir.h`. It relies heavily on dialect operation vectors including `open`, `close`, `new_lease_key`, `set_lease_key`, `make_node`, and `set_file_info`, plus CIFS helpers such as `cifs_sb_tlink()`, `cifs_put_tlink()`, inode info query functions, cached directory open/close helpers, and fscache cookie functions.

## Integration Points
`dir.c` is called through CIFS inode and dentry operation tables elsewhere in the client. It integrates with `connect.c` through tcon lookup and multiuser tlink management. It supports DFS behavior by adding tree prefixes for DFS shares and by marking automount dentries after revalidation. It coordinates with file-open tracking through pending opens and `cifs_new_fileinfo()`, and with cached directory handles by invalidating cached entries when parent lease keys are used for create.

## Risks
Path construction is sensitive to buffer bounds, prepath duplication, DFS prefixes, separator conversion, and POSIX path mode. Create/open paths have many ownership transitions among fid, inode, dentry, pending open, tlink, open info buffers, and fscache state. Parent cached directory leases must be invalidated when creates may change directory contents. Case-insensitive compare assumes upper/lower forms have identical byte lengths in the local NLS. Negative dentry caching can return stale nonexistence if cached directory state is wrong.

## Test and Build Signals
Runtime signals include create/open with `O_CREAT`, `O_EXCL`, `O_TRUNC`, `O_DIRECT`, fscache write-only creates, POSIX extension creates, SMB2+ tmpfile, mknod, lookup retries on `-EAGAIN`, DFS automount dentries, case-insensitive mounts, prepath mounts, and forced shutdown paths. Build signals depend on `CONFIG_CIFS_ALLOW_INSECURE_LEGACY` for POSIX/Unix extension paths and SMB2+ operation vectors for tmpfile support.
