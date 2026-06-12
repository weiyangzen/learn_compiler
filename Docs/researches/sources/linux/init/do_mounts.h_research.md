# Research: sources/linux/init/do_mounts.h

## Purpose
`do_mounts.h` is the internal header shared by early root-mount and legacy ramdisk/initrd code. It declares mount entry points, root flags, device creation, optional ramdisk/initrd loaders, and file-close flushing.

## Important APIs/data structures
- `mount_root_generic()` and `mount_root()` are shared root mount helpers.
- `root_mountflags` exposes current root mount flags.
- `create_dev()` creates a block device node after unlinking any stale path.
- `rd_load_image()` is declared when `CONFIG_BLK_DEV_RAM` is enabled, otherwise stubbed to success-like `0`.
- `initrd_load()` is declared when `CONFIG_BLK_DEV_INITRD` is enabled, otherwise a no-op.
- `init_flush_fput()` flushes delayed file puts and task work.

## Control flow
`do_mounts.c` includes this header to call optional initrd/ramdisk support without scattering config checks. `do_mounts_initrd.c` and `do_mounts_rd.c` provide the real implementations when selected. `create_dev()` is used before mounting `/dev/root` or loading `/dev/ram`.

## Dependencies
The header includes kernel block, mount, root device, init syscall, file, and task work headers. It depends on init-time syscall wrappers such as `init_unlink()` and `init_mknod()`.

## Integration points
It keeps the `mounts.o` composite object connected across `do_mounts.o`, `do_mounts_rd.o`, and `do_mounts_initrd.o` as assembled by `init/Makefile`.

## Risks
Stub behavior must match caller expectations: `rd_load_image()` returning `0` means no legacy ramdisk was loaded. `create_dev()` overwrites any existing node at the path.

## Test/build signals
Build signals include clean compilation with and without `CONFIG_BLK_DEV_RAM` and `CONFIG_BLK_DEV_INITRD`. Runtime signals include successful creation of `/dev/root` or `/dev/ram` and no spurious mount errors after `init_flush_fput()`.
