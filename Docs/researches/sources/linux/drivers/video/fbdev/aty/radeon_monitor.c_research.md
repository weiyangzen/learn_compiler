# Research: sources/linux/drivers/video/fbdev/aty/radeon_monitor.c

## Purpose

`radeon_monitor.c` detects connected displays and builds the primary monitor mode database for `radeonfb`. It combines user-supplied monitor layout, Open Firmware properties, BIOS panel tables, I2C/DDC EDID reads, analog CRT probing, panel fixups, EDID mode conversion, and fallback VESA/default mode selection.

## Important APIs and Data Structures

- `radeonfb_default_var` is the 640x480x8 fallback `fb_var_screeninfo`.
- `enum radeon_montype` values from `radeonfb.h` represent CRT, LCD, DFP, TV, or no monitor.
- `struct panel_info` in `rinfo->panel_info` stores native panel timing, size, sync polarity, PLL divider hints, and power delay.
- Public functions are `radeon_probe_screens()`, `radeon_check_modes()`, and `radeon_match_mode()`.
- Internal helpers include OF parsing (`radeon_parse_montype_prop()`, `radeon_probe_OF_head()`), BIOS panel parsing (`radeon_get_panel_info_BIOS()`), connector-table debug parsing, analog CRT detection, monitor-layout parsing, panel fixups, and conversion between `fb_videomode` and `fb_var_screeninfo`.

## Control Flow

`radeon_probe_screens()` first parses BIOS connector information for debug visibility. If `monitor_layout` is supplied, it parses strings like `CRT`, `TMDS`, and `LVDS` for head 1 and head 2, optionally probes EDID over I2C, then ensures monitor 1 is valid by promoting monitor 2 or assuming CRT.

Without an explicit layout, it auto-detects. Single-head cards try OF, DVI DDC, VGA DDC, CRT2 DDC, then assume CRT. Dual-head cards first inspect BIOS connector data for reversed DAC/TMDS routing, probe primary and secondary heads via OF and DDC, detect non-DDC laptop panels through BIOS scratch/LVDS state, probe analog CRT presence by temporarily programming DAC comparator registers, then normalize cases where only the secondary head was found. Reversed TMDS can cause EDID/type swapping between heads. If `ignore_edid` is set, any captured EDID is freed before returning.

`radeon_check_modes()` initializes the fbdev var and modelist, reads LCD panel info from BIOS when applicable, parses EDID for panel timing if BIOS dividers are not forced, applies platform fixups, and constructs a default mode from panel data when valid. It converts EDID to `info->monspecs` and the modelist, guesses panel size from flat-panel stretch registers when necessary, applies `mode_option` if supplied, uses pSeries fallback modes for certain IBM systems, otherwise selects preferred or first EDID mode. It always adds the chosen `info->var` to the modelist.

`radeon_match_mode()` is called from base `fb_check_var()`. For test/now activations it validates direct timings when there is no scaler and EDID data exists. For find-style requests, it searches the EDID mode database first, optionally VESA modes when a flat-panel scaler is available, and returns the closest mode not smaller than the request.

## Dependencies

The file depends on `radeonfb.h`, `../edid.h`, fbdev EDID/modelist helpers, VESA mode tables, optional I2C helpers, optional Open Firmware APIs on PPC/SPARC, and many Radeon register constants for BIOS/CRTC/LVDS/DAC probing.

## Integration Points

- Called by `radeon_base.c` after I2C bus creation and PLL discovery, before initial mode programming.
- Supplies `rinfo->mon1_type`, `mon2_type`, `mon1_EDID`, `mon2_EDID`, `mon1_modedb`, `mon1_dbsize`, and `panel_info`, which are consumed by mode validation/programming and sysfs EDID exposure.
- Calls `radeon_probe_i2c_connector()` from `radeon_i2c.c` when I2C support is built.
- Uses BIOS mapping fields `bios_seg` and `fp_bios_start` populated by `radeon_base.c`.
- The panel power delay and native timings influence LVDS blanking and mode programming in `radeon_base.c`.

## Risks

- Display detection is heuristic and legacy-hardware-specific; BIOS connector parsing is explicitly debug-oriented and not a complete connector model.
- Analog CRT probing temporarily changes PLL, CRTC, DAC, and DAC extension registers; failure to restore accurately would affect display output.
- EDID ownership crosses files. This file may allocate/free EDID, while base cleanup also frees retained pointers.
- Panel timing derivation from BIOS offsets, EDID, and stretch registers assumes valid firmware data; broken firmware can force CRT fallback or bad panel timings.
- `radeon_parse_monitor_layout()` truncates tokens to four characters and accepts only exact legacy labels.
- `radeon_match_mode()` uses a simple distance metric and may choose a mode with a higher refresh/timing profile than expected if it is the closest size match.

## Test and Build Signals

- Build matrix should include `CONFIG_FB_RADEON_I2C`, `CONFIG_PPC`, `CONFIG_SPARC`, and `CONFIG_PPC_PSERIES` variations.
- Runtime logs include monitor type discovery, EDID presence, BIOS panel ID/size/timing, reversed DAC/TMDS messages, and fallback warnings.
- Functional tests should cover explicit `monitor_layout`, `ignore_edid`, EDID-provided modes, LCD native mode setup, CRT fallback, and `FB_ACTIVATE_TEST/NOW/FIND` mode validation.
- Hardware validation needs single-head, dual-head, mobility LVDS, DVI/DFP, VGA CRT, and systems with OF-provided display data.
