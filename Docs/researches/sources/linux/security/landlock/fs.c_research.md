# Research: sources/linux/security/landlock/fs.c

## Purpose
Implements Landlock filesystem object management and LSM hooks for path operations, mount topology changes, Unix socket path resolution, open-file truncation/ioctl checks, and file-owner signal scoping.

## Important APIs and Data Structures
- `landlock_append_fs_rule()` attaches filesystem rules to inode-backed Landlock objects.
- `get_inode_object()` creates or retrieves `struct landlock_object` for an inode.
- `is_access_to_paths_allowed()` walks path hierarchies and clears per-layer access masks when rules grant access.
- `current_check_refer_path()` handles link/rename/reparenting, including `LANDLOCK_ACCESS_FS_REFER` and `RENAME_EXCHANGE`.
- `hook_file_open()` records `landlock_file(file)->allowed_access` and audit deny masks for later operations.
- LSM hooks cover inode free, superblock delete/mount/remount/umount/pivot, path create/remove/link/rename/truncate, Unix socket lookup, file open/truncate/ioctl, file owner, and file security free.

## Control Flow
Adding a rule validates file-vs-directory rights, gets an inode object, converts relative rights to absolute handled rights, and inserts into the ruleset RB tree. Access checks initialize per-layer masks from the current domain, walk dentries and mount roots upward, unmask layers for matching rules, and deny when any requested layer remains. Link/rename checks additionally compare source and destination hierarchy restrictions to avoid access widening, returning `-EACCES` for missing create/remove permissions or `-EXDEV` for forbidden reparenting. Open-file checks precompute optional truncate/ioctl rights so later `file_truncate` and `file_ioctl` enforce rights from open time.

## Dependencies
Depends on VFS dentries, paths, mounts, inodes, files, LSM hooks, Unix sockets, audit helpers, Landlock objects/rulesets/credentials, RCU, spinlocks, and KUnit for internal tests.

## Integration Points
Registered by `landlock_add_fs_hooks()` from `setup.c`. Rules are stored through `ruleset.c`, inode object lifetime is shared with `object.c`, and denial logging flows through `audit.c`. `fs.h` defines the LSM blobs used here.

## Risks
The path walker is security-critical around bind mounts, disconnected roots, internal mounts, and `REFER` semantics. Inode object lifetime involves RCU, inode locks, object locks, superblock teardown waits, and `iput()` ordering. Open-file optional rights must remain consistent across descriptor passing. The device ioctl allowlist must track VFS ioctl behavior.

## Test/Build Signals
KUnit tests cover `no_more_access()`, request scoping, and `EACCES` vs `EXDEV` helper behavior. Runtime coverage should include create/remove/open/truncate/ioctl/link/rename, bind-mount disconnected directories, mount topology denial, Unix socket path resolution, and descriptor passing between domains.
