# Research: sources/linux/drivers/video/fbdev/core/fbmem.c

## Purpose
`fbmem.c` is the core framebuffer device registration and lifecycle manager. It owns the global framebuffer class, registered `fb_info` array, common mode-setting helpers, panning, blanking, pixmap scratch-buffer helpers, suspend signaling, procfs/chrdev initialization, and modelist refresh logic.

## Important APIs and Data Structures
Global state includes `fb_class`, `registration_lock`, `registered_fb[FB_MAX]`, and `num_registered_fb`. Public APIs include `get_fb_info()`, `put_fb_info()`, `fb_get_color_depth()`, `fb_pad_aligned_buffer()`, `fb_pad_unaligned_buffer()`, `fb_get_buffer_offset()`, `fb_pan_display()`, `fb_set_var()`, `fb_blank()`, `register_framebuffer()`, `unregister_framebuffer()`, `devm_register_framebuffer()`, `fb_set_suspend()`, `fb_new_modelist()`, and `fb_modesetting_disabled()`.

## Control Flow
Initialization creates the `graphics` class, procfs entries, framebuffer character device, and fbcon integration. Registration validates endian math support, finds a free node, initializes the modelist from current `var`, initializes locks and pixmap defaults, creates the sysfs device, configures VT-switch PM requirements, stores the framebuffer in the global array, and notifies fbcon. Unregistration destroys the sysfs device, unregisters PM VT switching, unbinds fbcon, frees default pixmap storage, deletes fbcon model references, destroys the modelist, removes the global entry, notifies fbcon, and drops the final reference. `fb_set_var()` validates requested modes, invokes driver `fb_check_var()` and `fb_set_par()`, updates panning and colormap, adds the current mode to the modelist, and notifies LCD clients.

## Dependencies
The file depends on framebuffer driver `fb_ops`, fbcon hooks, procfs and chrdev helpers from `fb_internal.h`, LCD and LED backlight notification APIs, nomodeset helpers, PM VT switching, modelist helpers, cmap handling, and kernel reference counting/mutex primitives.

## Integration Points
Framebuffer drivers call `register_framebuffer()` or `devm_register_framebuffer()` after populating `fb_info`. User-space mode-setting and sysfs paths eventually call `fb_set_var()`, `fb_pan_display()`, and `fb_blank()`. fbcon uses the exported pixmap and color-depth helpers and receives registration, unregistration, suspend/resume, and modelist events from this file.

## Risks
Registration and unregistration are serialized by `registration_lock`, but fbcon locking is separately console-lock based. `fb_set_var()` mutates `info->var` before `fb_set_par()` and must roll back on failure. Mode validation includes overflow checks and virtual-resolution checks; drivers that fail to adjust virtual resolution are rejected. Pixmap scratch-buffer reuse depends on sync callbacks when asynchronous acceleration is possible. Incorrect endian capability flags can reject otherwise usable hardware.

## Test and Build Signals
Build signals include framebuffer core as built-in or module, procfs and chrdev helpers, and fbcon linkage. Runtime signals include `/dev/fb*` and `/sys/class/graphics/fb*` creation, correct register/unregister behavior, panning bounds validation, blank/unblank notifications, `nomodeset` rejection through `fb_modesetting_disabled()`, and modelist pruning via `fb_new_modelist()`.
