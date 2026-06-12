# Research: sources/linux/drivers/media/usb/uvc/uvc_debugfs.c

## Purpose
This file provides debugfs support for UVC stream statistics. It creates a global `uvcvideo` debugfs directory and per-stream directories containing a read-only `stats` file.

## Important APIs/data structures
`struct uvc_debugfs_buffer` stores one formatted statistics snapshot. `uvc_debugfs_stats_fops` implements open/read/release. `uvc_debugfs_root_dir` stores the global debugfs root. Public helpers are `uvc_debugfs_init()`, `uvc_debugfs_cleanup()`, `uvc_debugfs_init_stream()`, and `uvc_debugfs_cleanup_stream()`.

## Control flow
Module initialization calls `uvc_debugfs_init()` to create `usb_debug_root/uvcvideo`. When a stream is registered, `uvc_debugfs_init_stream()` creates a directory named from bus, device, and interface numbers, then creates `stats`. Opening `stats` allocates a buffer and fills it with `uvc_video_stats_dump()`. Reads use `simple_read_from_buffer()`, and release frees the snapshot. Stream/device cleanup removes the per-stream or global debugfs directories recursively.

## Dependencies
The file depends on Linux debugfs, USB debug root support, slab allocation, simple read helpers, and UVC stream/statistics definitions from `uvcvideo.h`.

## Integration points
`uvc_driver.c` initializes and cleans up the global debugfs root during module init/exit and calls stream init/cleanup around video registration/unregistration. The statistics content comes from video streaming code outside this file through `uvc_video_stats_dump()`.

## Risks
Debugfs may be unavailable or disabled, so callers must tolerate a NULL root. Statistics are snapshots taken at open time, not live reads. Buffer size is fixed at 1024 bytes, so dump output must fit or truncate according to the producer's count. Cleanup must run for every registered stream to avoid stale debugfs dentries.

## Test/build signals
Build signals include compilation with debugfs APIs available in the kernel configuration. Runtime signals include `/sys/kernel/debug/usb/uvcvideo/<bus>-<dev>-<intf>/stats` appearing for streams and disappearing on disconnect, readable stats content, and no allocation leak across repeated opens.
