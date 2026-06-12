# Research: sources/linux/drivers/gpu/drm/sysfb/vesadrm.c

## Purpose
This file implements a DRM/KMS driver for VESA BIOS Extension framebuffers exposed through x86 sysfb platform devices.

## Important APIs/Data Structures
`struct vesadrm_device` embeds `struct drm_sysfb_device`, stores optional VESA protected-mode palette state on x86_32, a `cmap_write` callback, and KMS objects. It supports gamma/palette management for VGA, PMI, indexed, and component framebuffer formats.

## Control Flow
Creation validates that `screen_info_video_type()` is `VIDEO_TYPE_VLFB`, derives format/dimensions/resource/stride/visible size from screen_info, selects a VGA or PMI colormap writer when available, stores optional firmware EDID, sets sysfb mode/format/pitch/gamma size, acquires and maps the framebuffer aperture, initializes KMS objects, enables color management when a palette writer exists, and resets mode config. Plane atomic check has VESA-specific fixups for C8 hardware when emulating XRGB8888 through RGB332 palette output. CRTC atomic flush reloads gamma or palette LUTs when color management changes.

## Dependencies
It depends on x86 sysfb/screen_info data, VGA IO ports, optional x86_32 VESA PMI assembly path, aperture helpers, DRM color management, EDID, GEM shmem/fbdev helpers, and shared sysfb helper callbacks.

## Integration Points
The platform driver binds to `"vesa-framebuffer"`. Kconfig limits it to X86 and sysfb-compatible configurations. Shared sysfb helpers handle fixed modes and shadow-plane blits, while this file adds VESA palette/gamma behavior.

## Risks
Palette programming may be unavailable for non-VGA VBE modes, producing a warning for indexed formats. The x86_32 PMI call path is architecture-specific and sensitive to firmware ABI. C8 emulation changes the CRTC output format to RGB332, so color management state must be flushed correctly when switching formats.

## Test/Build Signals
Build coverage should include X86, x86_32 PMI when applicable, and screen_info support. Runtime tests should cover VLFB detection, C8 and true-color modes, XRGB8888 emulation on C8 hardware, gamma LUT updates, EDID attachment, and aperture handoff.
