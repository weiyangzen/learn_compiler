# Research: sources/linux/fs/internal.h

## Purpose
This header declares internal VFS interfaces shared among files under `fs/`. It is not a public filesystem API; it stitches together block-device cache initialization, buffer helpers, name lookup/mutation helpers, mount namespace operations, open/close/chown/chmod/truncate internals, superblock helpers, inode helpers, and writeback counters.

## Important APIs/Data Structures
- Forward declarations cover core VFS types such as `super_block`, `file_system_type`, `fs_context`, `path`, `mount`, `mnt_idmap`, `shrink_control`, and `iov_iter`.
- `bdev_cache_init()`, `chrdev_init()`, `filename_init()`, and `mnt_init()` are init-time hooks for major VFS subsystems.
- Namei declarations include `filename_lookup()`, `filename_mkdirat()`, `filename_mknodat()`, `filename_unlinkat()`, `filename_renameat2()`, `filename_symlinkat()`, `filename_linkat()`, `vfs_tmpfile()`, and lookup helpers.
- Namespace declarations include `path_mount()`, `path_umount()`, `path_pivot_root()`, `lookup_mnt()`, `finish_automount()`, and remount/read-only helpers.
- File table helpers include allocation of regular/backing files, synchronous/asynchronous close helpers, and `file_put_write_access()` / `put_file_access()` inline cleanup helpers.
- Open and attribute declarations include `do_file_open*()`, `build_open_how()`, `build_open_flags()`, `do_ftruncate()`, `chmod_common()`, `chown_common()`, and `vfs_open()`.
- Inode/writeback declarations include `prune_icache_sb()`, `dentry_needs_remove_privs()`, `in_group_or_capable()`, and `get_nr_dirty_inodes()`.

## Control Flow
The header itself has no runtime flow, but it defines internal call paths used by syscall implementations and early-init helpers. For example, mount syscalls and init wrappers resolve paths and call `path_mount()`/`path_umount()`; open wrappers build `open_flags` and call `do_file_open()`; close paths use `put_file_access()` to release read/write accounting before final file release.

The read-only remount helpers `sb_start_ro_state_change()` and `sb_end_ro_state_change()` provide inline state transitions around superblock read-only changes. They update `s_readonly_remount` with write memory barriers so mount read-only checks and write-access acquisition observe consistent state.

## Dependencies
This header depends on internal consumers including `init.c`, ioctl/open/namei/namespace/super/inode/writeback implementation files, and configuration symbols such as `CONFIG_BLOCK`. It uses VFS structs and mount/file/inode accessors from public kernel headers included by the C files that include it.

## Integration Points
The file is included by VFS implementation files that need non-exported cross-file functions. It allows early init code to call normal VFS internals without user pointers, lets mount/namespace code share helpers with syscall code, and lets inode/writeback/superblock subsystems coordinate shrinkers and read-only transitions.

## Risks
Because this is an internal header, declarations can expose tight coupling between VFS implementation files. Adding public users outside `fs/` would make internal contracts harder to change. The inline write-access release helpers must mirror file acquisition paths, including backing-file write access. The read-only transition barriers are correctness-sensitive; weakening them can race remount state against `mnt_is_readonly()` and write access acquisition.

## Test/Build Signals
Build signals are absence of prototype mismatches across VFS object files and correct conditional compilation when `CONFIG_BLOCK` is disabled. Runtime signals come indirectly through mount/remount read-only transitions, early init filesystem operations, open/close accounting, inode shrinker operation, and file metadata syscalls.
