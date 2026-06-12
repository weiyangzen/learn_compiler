# Research: sources/linux/drivers/video/fbdev/vga16fb.c

## Purpose
`vga16fb.c` implements a legacy EGA/VGA framebuffer driver for 16-color VGA planar modes, with limited packed/chain-style variants and custom drawing routines that understand VGA latches and planes. It binds to firmware-created `ega-framebuffer` or `vga-framebuffer` platform devices when the boot mode is a supported EGA/VGA graphics mode.

## Important APIs/data structures
`struct vga16fb_par` stores saved VGA state, reference count, blanking state, selected mode flags, EGA/VGA capability, palette mask, clock/misc state, and computed CRTC register bytes. Static `vga16fb_defined` and `vga16fb_fix` describe the default 640x480x4 VGA planar framebuffer. `vga16fb_ops` provides open/release, default I/O-memory read/write/mmap, destroy, check/set mode, colormap, pan, blank, fillrect, copyarea, and imageblit.

Important helpers include VGA register access wrappers through `<video/vga.h>`, `vga16fb_check_var()` for CRTC calculation and memory limits, `vga16fb_set_par()` for sequencer/graphics/attribute/CRTC programming, `vga16fb_update_fix()` for fbdev type changes, custom planar drawing helpers, and `check_mode_supported()` for boot mode filtering.

## Control flow
Probe reads sysfb display info, accepts only EGA/VGA boot types and modes `0x0d`, `0x0e`, `0x10`, or `0x12`, reserves VGA memory, maps the physical VGA framebuffer, initializes `fb_info`, sets palette depth based on EGA versus VGA, allocates cmap, validates the default mode, acquires the aperture, registers fbdev, and stores driver data.

Opening the framebuffer saves VGA fonts, mode, and cmap on first user; releasing restores VGA state on the last user. Mode checking normalizes geometry, computes horizontal/vertical CRTC fields, chooses memory mode flags, clamps virtual memory to EGA/VGA limits, selects a nearest VGA pixel clock, and sets color component lengths. Setting the mode writes sequencer, CRTC, graphics controller, and attribute controller registers. Drawing operations use read-modify-write latch behavior for planar modes and fall back to `cfb_*` helpers for packed pixels.

## Dependencies
The file depends on x86-style VGA I/O ports, `screen_info`/sysfb platform data, fbdev core, aperture helpers, `save_vga()`/`restore_vga()`, and low-level I/O from `<asm/io.h>` and `<video/vga.h>`. It assumes the legacy VGA memory aperture at `VGA_FB_PHYS_BASE`.

## Integration points
It integrates with firmware framebuffer enumeration, fbcon, and possibly vgacon or other legacy VGA users sharing I/O and memory regions. The driver explicitly notes shared VGA resources as unresolved. Its fbdev pixmap settings restrict accelerated blits to widths that are multiples of 8, matching the planar drawing routines.

## Risks
Legacy VGA register programming is global machine state and can interfere with console or other VGA users. Several paths assume x/y alignment and width multiples; custom drawing can silently clip or return on unsupported regions. The reverse copy path in planar copy code is delicate because VGA latches require reads before writes. Blanking saves/restores selected registers but not the full state. Text-mode flags exist in code paths but the public validation only accepts 4/8 bpp graphics requests.

## Test/build signals
Build coverage requires fbdev, sysfb, and legacy VGA support. Runtime signals include successful binding only on supported boot modes, mapping `VGA_FB_PHYS_BASE`, `VGA16 VGA frame buffer device` registration, color map programming through EGA attributes or VGA DAC, panning via CRTC start registers, blank/unblank behavior, custom fill/copy/imageblit correctness in planar modes, and full VGA restore on last release.
