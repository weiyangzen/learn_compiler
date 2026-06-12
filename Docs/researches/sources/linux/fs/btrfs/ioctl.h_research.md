# Research: sources/linux/fs/btrfs/ioctl.h

## Purpose
This header declares the Btrfs ioctl and file-attribute interfaces exported from `ioctl.c` to the rest of the filesystem. It keeps the broad ioctl implementation private while exposing the VFS-facing dispatcher, compat dispatcher, fileattr hooks, supported-feature query, balance argument updater, and io_uring encoded I/O hooks.

## Important APIs/Data Structures
- `btrfs_ioctl(struct file *file, unsigned int cmd, unsigned long arg)` is the primary file-operation ioctl entry point.
- `btrfs_compat_ioctl()` is declared for compat builds and funnels 32-bit userspace commands into the main dispatcher.
- `btrfs_fileattr_get()` and `btrfs_fileattr_set()` provide VFS file attribute integration.
- `btrfs_ioctl_get_supported_features()` copies the supported/safe feature bitsets to userspace.
- `btrfs_sync_inode_flags_to_i_flags()` updates generic inode flags from Btrfs inode flags.
- `btrfs_update_ioctl_balance_args()` exports balance state into the ioctl ABI structure.
- `btrfs_uring_cmd()` and `btrfs_uring_read_extent_endio()` connect io_uring command handling to encoded read completion.

## Control Flow
Consumers include this header to call into `ioctl.c` rather than depending on its local helper functions. The VFS ioctl operation enters through `btrfs_ioctl()`, compat handling enters through `btrfs_compat_ioctl()`, fileattr operations enter through the `btrfs_fileattr_*` pair, and io_uring command dispatch enters through `btrfs_uring_cmd()`. `btrfs_uring_read_extent_endio()` is called later by encoded extent I/O completion to finish the io_uring command in task context.

## Dependencies
The header uses forward declarations for VFS, io_uring, and Btrfs structures to avoid pulling in the heavy ioctl implementation dependencies. It includes only `<linux/types.h>` because declarations need basic kernel types and `void __user` annotations.

## Integration Points
- The Btrfs file operations table can reference `btrfs_ioctl` and `btrfs_compat_ioctl`.
- The inode/fileattr operation setup can reference `btrfs_fileattr_get` and `btrfs_fileattr_set`.
- Feature and balance support in other Btrfs code can call the exported helpers without including `ioctl.c` internals.
- io_uring encoded read plumbing uses the two uring declarations to dispatch commands and complete extent reads.

## Risks
- The header is an ABI-adjacent boundary inside the kernel; prototype drift from `ioctl.c` would break builds immediately.
- Forward declarations keep dependencies small, but any added parameter requiring a complete type must be reflected by includes or moved to the C file.
- `btrfs_compat_ioctl` is declared unconditionally here while its definition is guarded by `CONFIG_COMPAT`; build integration must only wire it where available.

## Test/Build Signals
- A successful Btrfs build verifies that all exported prototypes match their definitions and consumers.
- Config matrix builds with and without `CONFIG_COMPAT` and io_uring support are important because this header declares interfaces used by guarded code paths.
- Runtime signals come indirectly from ioctl, fileattr, supported-feature, balance-progress, and encoded io_uring tests.
