# Research: sources/linux/include/linux/fbcon.h

## Purpose
This header declares the framebuffer console interface between fbdev devices and the virtual console layer.

## Important APIs/Data Structures
It declares `struct fb_blit_caps`, `struct fb_info`, `struct fb_var_screeninfo`, and `struct fb_videomode` dependencies and functions such as `fb_console_init`, `fb_console_exit`, `fbcon_fb_registered`, `fbcon_fb_unregistered`, `fbcon_fb_unbind`, `fbcon_suspended`, `fbcon_resumed`, `fbcon_modechange_possible`, `fbcon_update_vcs`, `fbcon_remap_all`, and con2fb map ioctl helpers.

## Control Flow
The fbdev core notifies fbcon when devices register, unregister, suspend, resume, change modes, or update modelists. fbcon then binds or remaps virtual consoles to framebuffer devices.

## Dependencies
It includes `linux/compiler_types.h` and relies on fbdev and console structures declared elsewhere.

## Integration Points
The main integration points are framebuffer registration and console binding/unbinding, including ioctl paths that map consoles to framebuffer instances.

## Risks
Mode-change decisions affect active consoles. Incorrect registration or unbind ordering can leave consoles referencing removed framebuffer state.

## Test/Build Signals
Build signals are fbcon and fbdev core compilation. Runtime signals include boot console handoff, framebuffer hot-unplug, suspend/resume, con2fbmap ioctls, and mode-change tests while virtual consoles are active.
