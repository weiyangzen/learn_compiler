# Research: sources/linux/drivers/video/fbdev/core/fb_defio.c

## Purpose
This file implements fbdev deferred I/O, allowing mmap writes to framebuffer memory to be tracked and flushed later through a driver callback. It is used by slow or shadowed framebuffers where immediate hardware updates on every CPU store are undesirable.

## Important APIs and Data Structures
The main exported APIs are `fb_deferred_io_mmap()`, `fb_deferred_io_fsync()`, `fb_deferred_io_init()`, `fb_deferred_io_open()`, `fb_deferred_io_release()`, and `fb_deferred_io_cleanup()`. Internal state uses `struct fb_deferred_io_state` and `struct fb_deferred_io_pageref` to track page references, dirty pages, krefs, mappings, delayed work, and address-space operations.

## Control Flow
Initialization installs delayed work and state. Mmap assigns deferred-I/O VM operations. Fault/page-mkwrite paths resolve the framebuffer page, create or find a page reference, mark pages dirty, and schedule delayed work. The work function calls the driver's deferred I/O callback with the dirty page list, then clears tracking. Fsync forces pending work. Release and cleanup cancel work and drop page references when the last mapping or user closes.

## Dependencies
The code depends on MM fault/mkwrite APIs, delayed work, page reference accounting, address-space operations, `struct fb_deferred_io`, fbdev file operations, and MMU conditionals for write-protect tracking.

## Integration Points
`fb_chrdev.c` calls open/release/fsync hooks when `info->fbdefio` is set. Drivers configure `info->fbdefio` and provide a deferred callback; helper Kconfig symbols select `FB_DEFERRED_IO` for memory helper bundles that need it.

## Risks
Reference counting and mapping lifetime are subtle: leaked page refs or premature release can corrupt memory. Dirty tracking depends on VM callbacks firing as expected. Drivers must tolerate batched, delayed updates and must flush all pending pages on fsync/cleanup.

## Test and Build Signals
Build coverage requires `CONFIG_FB_DEFERRED_IO`. Runtime signals include mmap writes eventually invoking the driver's deferred callback, fsync flushing immediately, clean unmap/close without page leaks, correct behavior across forked/shared mappings, and no work running after `fb_deferred_io_cleanup()`.
