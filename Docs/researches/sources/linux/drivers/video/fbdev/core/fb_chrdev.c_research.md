# Research: sources/linux/drivers/video/fbdev/core/fb_chrdev.c

## Purpose
This file implements the legacy `/dev/fb*` character-device interface. It routes file operations to the registered `fb_info` instance, handles standard fbdev ioctls, manages module and framebuffer references, and integrates deferred I/O open/release/fsync hooks.

## Important APIs and Data Structures
The public core APIs are `fb_register_chrdev()` and `fb_unregister_chrdev()`. Internally, `fb_fops` defines read, write, ioctl, compat ioctl, mmap, open, release, optional `get_unmapped_area`, optional fsync, and llseek. `file_fb_info()` validates `file->private_data` against `registered_fb[minor]` to avoid using stale framebuffer instances.

## Control Flow
Open gets the framebuffer by minor, requests `fb%d` autoload if needed, takes the driver module reference, calls driver `fb_open()`, and initializes deferred I/O if configured. Read/write verify state and dispatch to `info->fbops`. `do_fb_ioctl()` handles standard get/set var, get fix, cmap, pan, console mapping, and blank commands with the required fb and console locks, falling back to driver-specific `fb_ioctl`. Release tears down deferred I/O, calls driver release, drops the module, and releases the `fb_info` reference.

## Dependencies
The file depends on fbdev core globals such as `registered_fb`, reference helpers declared in `fb_internal.h`, console locking/fbcon ioctl helpers, user-copy APIs, `FB_MAJOR`, optional compat ABI support, optional deferred I/O, and optional no-MMU unmapped-area support.

## Integration Points
`fbmem` core initialization calls `fb_register_chrdev()` when `CONFIG_FB_DEVICE` is enabled. User programs accessing `/dev/fbN` reach all driver `fb_ops` through this dispatch layer.

## Risks
Locking order matters because mode changes and blanking take `console_lock()` plus `lock_fb_info()`. Compat structures truncate physical addresses to 32-bit fields by ABI design. Drivers must provide read/write/mmap operations when the corresponding file operation can be called, or warnings/errors result.

## Test and Build Signals
Build coverage requires `CONFIG_FB_DEVICE`, with additional paths under `CONFIG_COMPAT`, `CONFIG_FB_DEFERRED_IO`, and no-MMU unmapped area configs. Runtime signals include working open autoload, standard `FBIO*` ioctls, stale-device rejection after unregister, correct module refcounts, mmap serialization via `mm_lock`, and deferred-I/O fsync behavior.
