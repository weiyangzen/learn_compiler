# Research: sources/linux/drivers/video/fbdev/core/fb_io_fops.c

## Purpose
This file provides generic fbdev read, write, and mmap helpers for framebuffers whose memory lives in I/O address space. It is used by drivers that do not need custom file operations for their framebuffer aperture.

## Important APIs and Data Structures
The exported APIs are `fb_io_read()`, `fb_io_write()`, and `fb_io_mmap()`. They operate on `struct fb_info` fields `screen_base`, `screen_size`, `fix.smem_start`, `fix.smem_len`, `fix.mmio_start`, `fix.mmio_len`, `var.accel_flags`, `flags`, and optional `fbops->fb_sync`.

## Control Flow
Read/write validate `screen_base`, derive total size from `screen_size` or `fix.smem_len`, clamp offsets/counts, call `fb_sync()` if present, and transfer data page-sized chunks through temporary kernel buffers using `fb_memcpy_fromio()` or `fb_memcpy_toio()`. Mmap maps either framebuffer memory or, for offsets past the framebuffer aperture, MMIO registers, rejecting MMIO mmap when acceleration flags are set.

## Dependencies
The file depends on fbdev I/O access helpers, user-copy APIs, memory allocation, `vm_iomap_memory()`, framebuffer page-protection helpers, and module/export infrastructure.

## Integration Points
Drivers use these functions through `FB_DEFAULT_IOMEM_OPS` or related macros in their `fb_ops`. The legacy character device in `fb_chrdev.c` dispatches user read/write/mmap calls into these helpers.

## Risks
Using these helpers for `FBINFO_VIRTFB` buffers is flagged with a warning but may still behave incorrectly. Large reads/writes allocate only page-sized bounce buffers but still loop under user access, so partial-copy error handling matters. MMIO mmap offset calculations must stay consistent with userspace ABI expectations.

## Test and Build Signals
Build coverage requires `CONFIG_FB_IOMEM_FOPS`. Runtime signals include correct `/dev/fb*` read/write bounds behavior, `-EFBIG`/`-ENOSPC` write errors, synced transfers when hardware provides `fb_sync()`, framebuffer mmap success, and MMIO mmap rejection when acceleration flags disallow it.
