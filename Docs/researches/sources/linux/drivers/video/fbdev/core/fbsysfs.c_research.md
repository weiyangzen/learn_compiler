# Research: sources/linux/drivers/video/fbdev/core/fbsysfs.c

## Purpose
`fbsysfs.c` creates per-framebuffer sysfs devices and attributes under the graphics class. It exposes mode, modelist, bpp, rotation, virtual size, blanking, pan offset, name, stride, suspend state, and optional backlight curve controls.

## Important APIs and Data Structures
The public APIs are `fb_device_create(struct fb_info *fb_info)` and `fb_device_destroy(struct fb_info *fb_info)`. Internal sysfs handlers include `store_mode()`, `show_mode()`, `store_modes()`, `show_modes()`, `store_bpp()`, `store_rotate()`, `store_virtual()`, `store_blank()`, `store_pan()`, `store_fbstate()`, and optional `store_bl_curve()`/`show_bl_curve()`. Attribute definitions are grouped with `ATTRIBUTE_GROUPS(fb_device)`.

## Control Flow
Most mutating attributes copy `fb_info->var`, parse user input, and call `activate()`, which forces activation, takes `console_lock()`, locks the framebuffer info, calls `fb_set_var()`, then updates fbcon VCs. Mode writes compare the input string with entries from `fb_info->modelist`; modelist writes replace the list with a binary array of `struct fb_videomode` and use `fb_new_modelist()` to validate it. Blanking calls `fb_blank()` and notifies fbcon. Panning calls `fb_pan_display()`. State writes call `fb_set_suspend()`. Device creation uses `device_create_with_groups()` for `fb%d`.

## Dependencies
The file depends on the framebuffer class from `fbmem.c`, framebuffer mode/modelist helpers, fbcon update and blank hooks, console locking, the framebuffer major number, sysfs device attributes, and optional framebuffer backlight support.

## Integration Points
`fbmem.c` calls `fb_device_create()` during framebuffer registration and `fb_device_destroy()` during unregistration. Userspace interacts through `/sys/class/graphics/fbN/*`. fbcon receives mode and blanking updates through `fbcon_update_vcs()` and `fbcon_fb_blanked()`.

## Risks
Several inputs use `simple_strtoul()` and simple comma parsing, so malformed strings can be accepted partially or return `-EINVAL` late. `store_modes()` writes binary `struct fb_videomode` data through a sysfs text-like attribute, which is fragile ABI behavior. `store_console()` and cursor attributes are stubs returning zero. Mode activation crosses console and framebuffer locks, matching the broader fbdev locking complexity noted in fbcon.

## Test and Build Signals
Runtime signals include sysfs `fbN` device creation, readable/writable attributes, successful mode/bpp/rotate/virtual-size changes that update fbcon, panning bounds enforcement, blank/unblank behavior, state suspend/resume behavior, and optional backlight curve read/write validation.
