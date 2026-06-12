# Research: sources/linux/include/uapi/linux/fb.h

## Purpose
This header defines the legacy Linux framebuffer UAPI: ioctls, screen information structures, pixel format descriptors, colormaps, vblank status, acceleration descriptors, cursor control, and helper timing macros.

## Important APIs/Data Structures
Core ioctls include `FBIOGET_VSCREENINFO`, `FBIOPUT_VSCREENINFO`, `FBIOGET_FSCREENINFO`, colormap operations, panning, blanking, vblank, vsync wait, and cursor control. Important structs include `fb_fix_screeninfo`, `fb_var_screeninfo`, `fb_bitfield`, `fb_cmap`, `fb_con2fbmap`, `fb_vblank`, `fb_copyarea`, `fb_fillrect`, `fb_image`, and `fb_cursor`. Many `FB_TYPE_*`, `FB_VISUAL_*`, `FB_ACCEL_*`, activation, sync, video mode, rotation, and cursor flags define interpretation.

## Control Flow
The header encodes ioctl control paths: userspace queries fixed and variable screen info, proposes mode changes, maps framebuffer memory, controls colormaps/cursor/blanking, and waits for vertical sync.

## Dependencies
It includes `linux/types.h`, `linux/i2c.h`, and `linux/vesa.h`.

## Integration Points
It integrates with `/dev/fb*` drivers, boot splash systems, simple graphics applications, console mapping tools, and older display stacks.

## Risks
Several structs contain userspace pointers and `unsigned long` physical addresses, making compat and 32/64-bit layout important. The large accelerator enum has historical duplicate values. Incorrect pixel bitfield interpretation can corrupt displayed output.

## Test/Build Signals
Compile tests validate UAPI access. Runtime tests require framebuffer devices and should verify fixed/variable info ioctls, mmap rendering, colormap operations, panning, vblank reporting, and compat behavior.
