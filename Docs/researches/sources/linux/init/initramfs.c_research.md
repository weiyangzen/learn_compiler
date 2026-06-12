# Research: sources/linux/init/initramfs.c

## Purpose
`initramfs.c` extracts the built-in initramfs and optional bootloader-supplied initrd/initramfs into rootfs during early boot. It implements a streaming `newc`/`crc` cpio parser, optional decompression dispatch, initrd reservation/freeing, async population, and the public `wait_for_initramfs()` synchronization point.

## Important APIs/Data Structures
The key exported/internal APIs are `unpack_to_rootfs()`, `reserve_initrd_mem()`, `wait_for_initramfs()`, and the `rootfs_initcall(populate_rootfs)` hook. Parser state is held in `enum state`, `actions[]`, global `__initdata` header fields, temporary buffers for headers/names/symlinks, and a 32-bucket hardlink hash keyed by major/minor/inode. Optional mtime preservation uses `struct dir_entry` on `dir_list`. Initrd retention exposes `bin_attr_initrd` under sysfs when `retain_initrd` or `keepinitrd` is set.

## Control Flow
`populate_rootfs()` schedules `do_populate_rootfs()` on an exclusive async domain, enables usermode helpers, and optionally waits if `initramfs_async=0`. `do_populate_rootfs()` unpacks the built-in archive first, then the external initrd unless forced or absent. `unpack_to_rootfs()` loops over raw cpio records and compressed streams, calling `write_buffer()` or a detected decompressor with `flush_buffer()`. The finite-state parser reads headers, validates names, creates files/directories/devnodes/symlinks, streams file bodies with `xwrite()`, verifies optional CRC sums, and restores directory mtimes at the end.

## Dependencies
This file depends on init syscall wrappers, VFS helpers, decompressor selection from `<linux/decompress/generic.h>`, memblock/initrd globals, async infrastructure, security notification, and optional crashkernel, ramdisk, mtime, and keep-initrd configuration.

## Integration Points
`kernel_init_freeable()` waits via `wait_for_initramfs()` before opening `/dev/console` and preparing the namespace. `initramfs_test.c` uses `unpack_to_rootfs()` through `initramfs_internal.h`. Architecture code sets physical initrd fields consumed by `reserve_initrd_mem()`.

## Risks
The parser is stateful and global because it runs in early init; reentrancy is not intended. Path name validation, cpio padding, hardlink cleanup, checksum accounting, and partial writes are all security-sensitive. Async execution means early rootfs users must call `wait_for_initramfs()` or risk observing missing files. Initrd reservation must reject memory overlaps to avoid corrupting boot memory.

## Test/Build Signals
KUnit coverage in `initramfs_test.c` exercises extraction, unterminated names, data, checksums, hardlinks, many entries, padded names, and `PATH_MAX` names. Build behavior depends on `CONFIG_BLK_DEV_INITRD`, `CONFIG_INITRAMFS_PRESERVE_MTIME`, `CONFIG_BLK_DEV_RAM`, `CONFIG_CRASH_RESERVE`, and `CONFIG_ARCH_HAS_KEEPINITRD`.
