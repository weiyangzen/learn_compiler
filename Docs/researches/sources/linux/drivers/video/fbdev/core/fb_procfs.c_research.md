# Research: sources/linux/drivers/video/fbdev/core/fb_procfs.c

## Purpose
This file implements the legacy `/proc/fb` listing for fbdev. It exposes registered framebuffer node numbers and fixed IDs through a seq_file.

## Important APIs and Data Structures
The core APIs are `fb_init_procfs()` and `fb_cleanup_procfs()`. The seq operations are `fb_seq_start`, `fb_seq_next`, `fb_seq_stop`, and `fb_seq_show`. It reads `registered_fb[]`, `FB_MAX`, and `registration_lock` from the fbdev core.

## Control Flow
Initialization creates a proc seq entry named `fb`. Iteration locks `registration_lock`, walks indices from the current position to `FB_MAX`, and prints `node id` lines for non-NULL framebuffers. Cleanup removes the proc entry.

## Dependencies
It depends on procfs, seq_file, fbdev core registration globals, and the `CONFIG_FB_DEVICE` build path that includes procfs support.

## Integration Points
fbdev core initialization calls `fb_init_procfs()` when legacy device support is enabled, and teardown calls `fb_cleanup_procfs()`. Userspace tools can read `/proc/fb` to discover registered framebuffer devices.

## Risks
The proc output is a legacy ABI and must remain simple. Correct locking is required while walking `registered_fb[]`. If `fb_proc_dir_entry` is not set due to creation failure, cleanup must remain harmless.

## Test and Build Signals
Build coverage requires `CONFIG_FB_DEVICE`. Runtime signals include `/proc/fb` creation, one line per registered framebuffer with the expected ID, updates after unregister/register, and clean removal on fbdev core shutdown.
