# Research: sources/linux/fs/afs/mntpt.c

## Purpose
`mntpt.c` implements AFS mountpoint and autocell automount handling. It interprets special AFS symlink contents or pseudo-directory names, creates submount filesystem contexts, and manages expiry of automounted vfsmounts.

## Important APIs/Data Structures
- `afs_mntpt_inode_operations`, `afs_autocell_inode_operations`, and `afs_mntpt_file_operations` define behavior for mountpoint inodes.
- `afs_d_automount(struct path *path)` is the dentry automount hook.
- `afs_mntpt_set_params()` populates a submount `fs_context` from a mountpoint dentry.
- `afs_vfsmounts`, `afs_mntpt_expiry_timer`, and `afs_mntpt_expiry_timeout` track automount expiry.

## Control Flow
Lookup and open on mountpoint directories reject direct access with `-EREMOTE`. During automount, `fs_context_for_submount()` creates an AFS submount context, `afs_mntpt_set_params()` copies the source net namespace and derives cell/volume parameters, then `fc_mount()` creates the mount. Pseudo-directory mountpoints use the dentry name and mount `root.cell`; ordinary AFS mountpoints read symlink content through `afs_get_link()` and parse it as a source string. Successful automounts are added to an expiry list and periodically passed to `mark_mounts_for_expiry()`.

## Dependencies
The file depends on VFS automount, `fs_context`, namei, mount expiry APIs, AFS symlink reading, cell lookup/use/unuse, and superblock context parsing from `super.c`.

## Integration Points
Mountpoint inodes are assigned these operations by inode/status handling elsewhere. `super.c` supplies `afs_fs_type` and parses the `"source"` string generated here. `symlink.c` provides `afs_get_link()`/`afs_readlink()`. `main.c` and `super.c` call teardown paths that eventually cancel the mountpoint expiry timer.

## Risks
Mountpoint parsing must preserve AFS semantics such as `%`/`#` source selectors, backup-volume crossing restrictions, RW forcing from RW parents, and autocell dot-prefix behavior. The timer assumes `afs_vfsmounts` is empty at shutdown. Reading special symlink content is bounded to `PAGE_SIZE - 1`, so malformed or oversized mountpoints return errors.

## Test/Build Signals
Build coverage comes through inode operation tables and automount hooks. Runtime testing should cover direct access returning `-EREMOTE`, pseudo-cell automounts, symlink mountpoints ending in `.`, RW/RO/backup suffixes, backup-to-backup rejection, and expiry timer cleanup during filesystem unload.
