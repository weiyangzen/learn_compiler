# Research: sources/linux/fs/devpts/inode.c

## Purpose
Implements the devpts filesystem used for Unix98 PTY slave nodes and per-instance `ptmx` handling. It provides mount context parsing, superblock setup, PTY index allocation, PTY node creation/removal, and helpers used by tty code to acquire the correct devpts instance.

## Important APIs/Data Structures
Exports or provides `devpts_mntget`, `devpts_acquire`, `devpts_release`, `devpts_new_index`, `devpts_kill_index`, `devpts_pty_new`, `devpts_get_priv`, and `devpts_pty_kill`. Important state includes global sysctl variables `pty_limit`, `pty_reserve`, and `pty_count`; per-mount `struct pts_fs_info`; mount options in `struct pts_mount_opts`; and an `ida` tracking allocated PTY indexes.

## Control Flow
Mount setup allocates `pts_fs_info`, initializes defaults, reserves legacy initial namespace capacity when appropriate, parses `uid`, `gid`, `mode`, `ptmxmode`, `newinstance`, and `max`, and creates a nodev superblock. `devpts_fill_super` creates the root directory and `mknod_ptmx` creates the per-instance `ptmx` character device with requested mode.

`devpts_acquire` and `devpts_mntget` resolve a file path to the matching devpts mount, handling direct `/dev/pts/ptmx` and bind-mounted or external `/dev/ptmx` cases through `path_pts` and mount traversal. PTY allocation increments the global count, checks the per-instance and global limits, and allocates an IDA index. `devpts_pty_new` creates `/dev/pts/<index>` as a persistent character device with configured ownership/mode and caller private data. `devpts_pty_kill` clears private data, drops link count, unhashed the dentry, emits fsnotify, and makes it discardable.

## Dependencies
Depends on VFS fs_context parsing, simple directory helpers, IDA allocation, tty major/minor definitions, sysctl registration under `kernel/pty`, mount/path helpers, devpts public headers, fsnotify, and dcache persistence/discard APIs.

## Integration Points
TTY/PTY code uses this file to find the devpts instance for a `ptmx` open, allocate/free PTY indexes, and create/remove slave dentries. Userspace sees mount options in `/proc/mounts` and PTY limits through `/proc/sys/kernel/pty`.

## Risks
PTY accounting must balance `atomic_inc`/`atomic_dec` around IDA allocation failures and removals. Path resolution must reject mismatched devpts instances to avoid creating slaves in the wrong namespace. Remount updates deliberately preserve `reserve`, so changing this behavior can break UAPI. `ptmx_inode` is borrowed state and must exist before mode updates.

## Test/Build Signals
Build signal is filesystem registration through `module_init(init_devpts_fs)`. Runtime signals include successful mounting with `ptmx`, correct `kernel/pty/{max,reserve,nr}` values, enforcing `max` and reserve limits, creating/removing `/dev/pts/<n>`, and correct behavior for bind-mounted `/dev/pts/ptmx`.
