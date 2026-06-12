# Research: sources/linux/drivers/video/fbdev/core/fb_internal.h

## Purpose
This header declares fbdev core-internal interfaces shared among core source files. It hides optional features behind inline stubs so the core can compile with or without legacy devices, logo rendering, procfs, and sysfs device nodes.

## Important APIs and Data Structures
Declarations include `fb_register_chrdev()`, `fb_unregister_chrdev()`, `fb_prepare_logo()`, `fb_show_logo()`, `get_fb_info()`, `put_fb_info()`, `fb_init_procfs()`, `fb_cleanup_procfs()`, `fb_device_create()`, and `fb_device_destroy()`. Stub implementations return success or no-op values when the matching feature is disabled.

## Control Flow
There is no runtime control flow in the enabled declarations. Build-time conditionals select real prototypes or inline stubs based on `CONFIG_FB_DEVICE` and `CONFIG_LOGO`, allowing callers to avoid their own preprocessor branching.

## Dependencies
It depends on `linux/fb.h` types and on configuration symbols that decide which core objects are built by the Makefile.

## Integration Points
`fb_chrdev.c`, `fb_procfs.c`, `fb_logo.c`, `fbsysfs.c`, and central fb memory/registration code use this header to call each other without exporting these interfaces to drivers.

## Risks
Stub return values must match caller expectations. For example, `fb_device_create()` returning `0` when `FB_DEVICE` is disabled means registration can proceed without legacy device files. Any prototype drift between this header and implementing files causes build failures only for affected configs.

## Test and Build Signals
Build signals include successful fbdev core compilation with `FB_DEVICE=y/n` and `CONFIG_LOGO=y/n`. Runtime signals include character-device/procfs/sysfs setup only when enabled and no dead references to disabled objects.
