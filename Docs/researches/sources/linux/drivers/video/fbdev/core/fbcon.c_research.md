# Research: sources/linux/drivers/video/fbdev/core/fbcon.c

## Purpose
`fbcon.c` is the framebuffer-backed Linux virtual terminal console driver. It binds VCs to registered `fb_info` devices, selects blitting and rotation backends, manages fonts, cursor blinking, scrolling, blanking, mode changes, boot logos, sysfs controls for fbcon, and fbcon reactions to framebuffer registration and removal.

## Important APIs and Data Structures
The central state is `fb_display[MAX_NR_CONSOLES]`, `con2fb_map[]`, `con2fb_map_boot[]`, `fbcon_registered_fb[]`, `info_idx`, and per-framebuffer `struct fbcon_par`. The file implements the `struct consw fb_con` callbacks: startup, init/deinit, clear, putcs, cursor, scroll, switch, blank, font get/set/default, palette, invert, and resize. Exported integration APIs include `fbcon_update_vcs()`, `fbcon_modechange_possible()`, `fbcon_mode_deleted()`, `fbcon_delete_modelist()`, `fbcon_fb_unbind()`, `fbcon_fb_unregistered()`, `fbcon_remap_all()`, `fbcon_fb_registered()`, `fbcon_fb_blanked()`, `fbcon_new_modelist()`, `fbcon_get_requirement()`, and the con2fb map ioctls.

## Control Flow
Boot/module setup parses `fbcon=` options for font, VC range, mapping, rotation, margins, logo placement, and deferred takeover behavior. `fb_console_init()` creates the global fbcon device, initializes console-to-framebuffer maps, and either registers an output notifier for deferred takeover or lets registration proceed immediately. `fbcon_fb_registered()` records a new framebuffer and either takes over the console or maps matching VCs. Console initialization opens the selected framebuffer, copies/validates display mode data, chooses fonts and blitting ops, prepares the boot logo, resizes the VC to font cells, clears margins, and sets palette state. Runtime paths dispatch console operations through `par->bitops`, with scroll code choosing between redraw, copy, pan, and wrap strategies. Mode and suspend events flow from fbmem/sysfs into `fbcon_modechanged()`, `fbcon_set_all_vcs()`, `fbcon_suspended()`, and `fbcon_resumed()`.

## Dependencies
The file depends on VT and console core locking, `struct fb_info` and `fb_ops`, mode database helpers, font helpers, selection/vt buffer helpers, framebuffer logo helpers, `fb_internal.h`, `fbcon.h`, `fbcon_rotate.h`, optional tile blitting, optional software rotation, optional primary-device detection, optional deferred takeover, sysfs device attributes, workqueues, module references, and PCI/vga-switcheroo hooks.

## Integration Points
Framebuffer registration in `fbmem.c` calls `fbcon_fb_registered()` and unregistration calls `fbcon_fb_unbind()`/`fbcon_fb_unregistered()`. Sysfs attribute changes in `fbsysfs.c` eventually call `fbcon_update_vcs()`, blank paths call `fbcon_fb_blanked()`, and mode-list maintenance calls `fbcon_mode_deleted()`/`fbcon_new_modelist()`. Rotation backends are selected through `fbcon_set_bitops_*()` helpers, and low-level drawing routes through driver `fb_copyarea`, `fb_fillrect`, `fb_imageblit`, `fb_cursor`, `fb_pan_display`, and `fb_blank`.

## Risks
The file explicitly documents incomplete locking: fbcon state is mainly protected by `console_lock`, while framebuffer userspace and fbcon may still race around `fb_info` locking. Mapping transitions are sensitive to console registration state, deferred takeover, and device unregistration order. Rotation, panning, wrapping, and font changes require careful coordinate conversion and buffer lifetime handling. Cursor work must be canceled before freeing `fbcon_par`. Mode deletion is blocked only if current fbcon displays still point at the mode. Boot-logo and scrollback state interact with VC geometry and can produce subtle visual corruption if dimensions are wrong.

## Test and Build Signals
Build coverage should include `CONFIG_FRAMEBUFFER_CONSOLE`, with variants for rotation, deferred takeover, tile blitting, logo support, and VT hardware console binding. Runtime signals include successful fbcon takeover, `/sys/class/graphics/fbcon/{rotate,rotate_all,cursor_blink}` behavior, `FBIOPUT_CON2FBMAP`/`FBIOGET_CON2FBMAP`, VT switching, font changes, blank/unblank, framebuffer registration/unregistration, and mode changes that resize all mapped text consoles.
