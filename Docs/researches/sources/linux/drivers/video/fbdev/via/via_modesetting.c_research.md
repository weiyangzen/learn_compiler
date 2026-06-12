# Research: sources/linux/drivers/video/fbdev/via/via_modesetting.c

## Purpose
`via_modesetting.c` contains basic CRTC programming helpers that convert abstract display timing, framebuffer address, pitch, and color-depth values into VIA primary/secondary display registers.

## Important APIs/Data Structures
Public functions are `via_set_primary_timing()`, `via_set_secondary_timing()`, `via_set_primary_address()`, `via_set_secondary_address()`, `via_set_primary_pitch()`, `via_set_secondary_pitch()`, `via_set_primary_color_depth()`, and `via_set_secondary_color_depth()`. They operate on `struct via_display_timing` from `via_modesetting.h`.

## Control Flow
Primary timing divides horizontal values by 8, applies VGA-style offsets, unlocks protected CRTC registers, writes split low/high fields across CR registers, re-locks, and toggles timing reset. Secondary timing writes a separate CR50-CR5F register bank. Address and pitch helpers split byte offsets into hardware fields. Color-depth helpers switch requested bpp/depth to hardware bit patterns and warn on unsupported depths.

## Dependencies
It includes Linux kernel and VIA core headers, `via_modesetting.h`, `share.h`, and `debug.h`, and depends on `via_write_reg()` / `via_write_reg_mask()`.

## Integration Points
`lcd.c`, `viafbdev.c`, and low-level mode code call these helpers during `viafb_setmode()` and panel setup. Panning uses address helpers to update scanout base.

## Risks
Register bit packing is precise and chip-sensitive. Secondary display has stricter alignment assumptions. Unsupported depths only warn and return, so callers must validate modes earlier.

## Test/Build Signals
Build verifies type/prototype consistency. Runtime validation requires setting primary and secondary displays at representative modes, panning, and all supported color depths, checking for blanking or shifted images.
