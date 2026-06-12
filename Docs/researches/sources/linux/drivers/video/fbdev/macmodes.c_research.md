# Research: sources/linux/drivers/video/fbdev/macmodes.c

## Purpose
This file provides a small MacOS video mode library for framebuffer drivers. It maps Apple-style `vmode` and `cmode` values to Linux `struct fb_var_screeninfo`, maps monitor sense codes to default modes, and lets drivers search the Mac mode database by name.

## Important APIs and Data Structures
Exported APIs are `mac_vmode_to_var()`, `mac_var_to_vmode()`, `mac_map_monitor_sense()`, and `mac_find_mode()`. `mac_modedb[]` stores named `struct fb_videomode` timings for supported Mac modes. `mac_modes[]` maps numeric `VMODE_*` constants to entries in `mac_modedb[]`, and `mac_monitors[]` maps Macintosh monitor sense values to `VMODE_*` defaults.

## Control Flow
`mac_vmode_to_var()` finds the requested `vmode`, clears the target var, fills RGB/transparency bitfields from `cmode`, then copies timing and resolution data from the selected videomode. `mac_var_to_vmode()` derives a `cmode` from bits-per-pixel, searches ordered modes for a matching or closest larger resolution with compatible clock and interlace flags, then refines within same-resolution clock variants. `mac_map_monitor_sense()` performs a linear lookup with a catch-all final entry. `mac_find_mode()` selects `mac_modedb[]` only for mode strings beginning with `mac`, otherwise it falls back to the generic fb mode database through `fb_find_mode()`.

## Dependencies
The implementation depends on fbdev mode structures and helpers, errno values, string helpers, module export support, and the constants/prototypes from `macmodes.h`.

## Integration Points
Framebuffer drivers on PowerMac or Macintosh-compatible paths use this library to translate firmware/NVRAM monitor choices into Linux fbdev modes. In the listed Matrox files, `matroxfb_base.h` conditionally includes `macmodes.h` under `CONFIG_PPC_PMAC`, and `matroxfb_base.c` can call `mac_vmode_to_var()` when applying `vmode`/`cmode` defaults.

## Risks
The comments state that `mac_modedb[]` and `mac_modes[]` ordering is important; reordering can break closest-mode selection. Several interlaced modes are listed only in comments under `#if 0`, but monitor sense values still refer to some of those `VMODE_*` constants, so converting those modes through `mac_vmode_to_var()` can fail. `mac_var_to_vmode()` uses simple comparisons and may select a larger mode instead of rejecting a near miss.

## Test and Build Signals
Build signals are successful exports of the four public functions. Tests should cover every declared `VMODE_*` that is expected to be convertible, all `CMODE_*` values, invalid mode/depth error returns, monitor sense fallback behavior, and `mac_find_mode()` behavior for both `mac*` and non-Mac mode strings.
