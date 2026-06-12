# Research: sources/linux/fs/ecryptfs/main.c

## Purpose

`main.c` implements module parameters, mount option parsing and validation, filesystem registration, superblock setup/teardown, lower-file reference management, kmem cache lifecycle, sysfs version reporting, and module init/exit sequencing for eCryptfs.

## Important APIs/Data Structures

- Module parameters: `ecryptfs_verbosity`, `ecryptfs_message_buf_len`, `ecryptfs_message_wait_timeout`, and `ecryptfs_number_of_users`.
- `ecryptfs_get_lower_file()` and `ecryptfs_put_lower_file()` manage the inode-level shared lower file and reference count.
- `ecryptfs_fs_param_spec`, `ecryptfs_parse_param()`, and `ecryptfs_validate_options()` define and validate mount options.
- `ecryptfs_get_tree()` creates the eCryptfs superblock over a lower directory.
- `ecryptfs_init_fs_context()` allocates mount context and `ecryptfs_sb_info`.
- `ecryptfs_cache_infos` drives creation/destruction of all eCryptfs slab caches.
- `ecryptfs_init()` and `ecryptfs_exit()` are the module lifecycle entry points.

## Control Flow

Module init validates that the default extent size fits in a page, creates slab caches, registers sysfs attributes, starts the lower-open kthread, initializes messaging, initializes crypto state, and registers the filesystem. Failure unwinds in reverse order.

Mount context initialization allocates parser-private state plus superblock-private state and initializes mount crypto state. Parameter parsing records key signatures, cipher settings, metadata location, encrypted view, filename encryption, unlink behavior, mount-auth-token-only mode, and optional lower root owner checks. Validation requires at least one signature, fills defaults, verifies cipher codes, initializes cached TFMs, and resolves global auth tokens from the keyring.

`ecryptfs_get_tree()` resolves the lower source path, rejects recursive eCryptfs lower mounts and idmapped mounts, optionally checks lower root ownership, sets lower superblock and lower mount pointers, mirrors selected superblock fields, enforces stack depth limits, creates the root upper inode, binds the root lower dentry, and returns the root. Teardown drops the lower mount, destroys mount crypto state, and frees `sbi`.

Lower-file reference management increments an atomic count under a mutex; the first reference opens the lower file via `ecryptfs_privileged_open()`. The final put waits on upper writeback, fputs the lower file, and clears the pointer.

## Dependencies

This file depends on VFS mount/fs_context APIs, keyring validation from `keystore.c`, cipher helpers from `crypto.c`, kthread and messaging init, sysfs/kobject APIs, slab caches, fs stacking helpers, and lower path resolution.

## Integration Points

All listed eCryptfs source files rely on cache globals and module parameters defined here. `file.c`, `inode.c`, and lower I/O paths rely on `ecryptfs_get_lower_file()`/`put`. `crypto.c` consumes mount crypto defaults populated by mount parsing. `messaging.c`, `kthread.c`, and `crypto.c` are initialized and torn down by this file.

## Risks

Mount option validation is security-critical because it chooses keys, ciphers, metadata mode, encrypted view read-only behavior, and filename encryption policy. Lower-file refcount mistakes can leak files or prematurely close a shared lower handle. The mount path explicitly disallows recursive eCryptfs, idmapped mounts, FIPS mode, and excessive stack depth. The listed snapshot contains duplicate `case Opt_sig:` and duplicate `ctx = NULL;` lines; these are local source quality/build warning signals.

## Test/Build Signals

Build signals include compatibility with current fs_context, parser, sysfs, slab, and filesystem registration APIs. Runtime tests should cover mount option parsing aliases, missing signatures, bad ciphers, xattr metadata, encrypted view read-only mounts, filename encryption options, lower read-only mounts, lower owner checks, recursive mount rejection, idmapped mount rejection, module load/unload cleanup, and sysfs `fs/ecryptfs/version` output.
