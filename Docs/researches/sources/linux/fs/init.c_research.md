# Research: sources/linux/fs/init.c

## Purpose
This file provides early-init filesystem helpers that mimic selected syscalls without relying on userspace pointers or regular file-descriptor lookup. It is intended for `init/` and related kernel initialization code.

## Important APIs/Data Structures
- `init_pivot_root()`, `init_mount()`, and `init_umount()` wrap root pivoting, mounting, and unmounting using kernel paths.
- `init_chdir()` and `init_chroot()` update `current->fs` after path lookup, permission checks, and chroot security checks.
- `init_chown()`, `init_chmod()`, `init_utimes()`, and `init_stat()` perform metadata operations using VFS helpers.
- `init_mknod()`, `init_link()`, `init_symlink()`, `init_unlink()`, `init_mkdir()`, and `init_rmdir()` create/remove namespace entries through filename-based VFS internals.
- `init_dup()` allocates a descriptor and installs a referenced `struct file`.

## Control Flow
Each helper performs kernel-space path or filename preparation, calls the corresponding internal VFS operation, drops path references, and returns a negative errno or zero. Path-based helpers use `kern_path()` with operation-specific lookup flags; filename-based helpers use `CLASS(filename_kernel, ...)` cleanup annotations and call internal `filename_*` routines.

Mount operations resolve a mountpoint path and call `path_mount()` or `path_umount()`. `init_chdir()` and `init_chroot()` require directory lookup and execute/chdir permission; chroot additionally checks `CAP_SYS_CHROOT` and `security_path_chroot()`. Write-like metadata operations obtain write access where needed, perform the change, and drop write access before releasing the path.

## Dependencies
The file depends on VFS internals declared in `fs/internal.h`, path lookup from `namei`, mount namespace operations, `fs_struct` root/pwd setters, LSM hooks, capability checks, kernel filename wrappers, and file-descriptor allocation/install helpers.

## Integration Points
Early boot code can call these functions to assemble the initial root filesystem, create device nodes/directories/links, test access, change ownership/mode/timestamps, pivot root, and install initial file descriptors without issuing real syscalls. The functions bridge init code to normal VFS permission, mount, and metadata machinery.

## Risks
These helpers run during privileged early initialization, so path flags matter: following or not following symlinks changes security and boot behavior. `init_chroot()` must preserve the capability and LSM checks even though it is init-only. `init_dup()` transfers a new file reference into the fd table and must not leak the descriptor on failure. `init_chown()` must pair `mnt_want_write()` and `mnt_drop_write()` around `chown_common()`.

## Test/Build Signals
Build signals are successful linkage against `init_syscalls.h` callers and `fs/internal.h` VFS helpers. Runtime signals are early boot success for initramfs/rootfs setup paths, correct error returns for missing paths or permission failures, and no path/file reference leaks under failure injection.
