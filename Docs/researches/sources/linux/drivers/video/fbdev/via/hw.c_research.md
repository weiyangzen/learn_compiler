# Research: sources/linux/drivers/video/fbdev/via/hw.c

## Purpose
`hw.c` is the central VIA framebuffer hardware programming file. It handles chip initialization, output routing between IGA1/IGA2 and CRT/DVI/LCD devices, DAC palette initialization, FIFO/fetch-count programming, PLL clock selection, CRTC timing setup, full modeset sequencing, output power state, sync polarity, and device-string parsing.

## Important APIs/data structures
Major exported functions include `viafb_lock_crt()`, `viafb_unlock_crt()`, `viafb_set_iga_path()`, `viafb_set_primary_color_register()`, `viafb_set_secondary_color_register()`, `via_set_source()`, `via_set_state()`, `via_set_sync_polarity()`, `via_parse_odev()`, `via_odev_to_seq()`, `viafb_load_reg()`, `viafb_write_regx()`, `viafb_load_fetch_count_reg()`, `viafb_load_FIFO_reg()`, `viafb_set_vclock()`, `var_to_timing()`, `viafb_fill_crtc_timing()`, `viafb_init_chip_info()`, `viafb_update_device_setting()`, `viafb_init_dac()`, `viafb_setmode()`, `viafb_get_refresh()`, `viafb_set_dpa_gfx()`, and `viafb_fill_var_timing_info()`.

Important static data includes PLL limit tables for chip families, VGA/scaling register tables, FIFO/fetch register bit mappings, a 256-entry default palette LUT, device-name mappings for output parsing, and the `struct via_clock clock` function table.

## Control flow
Chip initialization starts with `via_clock_init()`, detects chip revision and 2D engine family, identifies TMDS/LVDS transmitters, initializes panel sizes/interfaces, computes IGA paths, and copies LCD display-method defaults. `viafb_set_iga_path()` uses global enabled-device flags, primary device, SAMM/dual-fb state, and OLPC override to fill shared IGA1/IGA2 device masks.

The main modeset `viafb_setmode()` powers screen/devices down, disables routed outputs, runs `hw_init()` to write common and chip-specific VGA extended registers, applies resolution patches, sets pitch/color depth/source routing, enables or disables IGA2, builds a second timing var for SAMM/dual-fb cases, programs CRT/DVI/LCD/LCD2 timings, sets CX700 display-channel mode when needed, records hotplug defaults, powers devices on, sets sync polarities, enables engine/display PLLs and clocks according to active IGAs, restores output states, and turns the screen back on.

Timing helpers convert fbdev margins into `struct via_display_timing`, program primary or secondary CRTC timing, load fetch count and FIFO thresholds, and set the VCLK through best-fit PLL configuration. FIFO programming selects chip-specific depth/threshold/expire constants and writes split bitfields via `viafb_load_reg()`.

## Dependencies
The file depends on VIA register access helpers, mode tables, PLL helpers from `via_clock.h`, DVI and LCD helpers, global `viafbinfo`/`viaparinfo` state, chip constants, output interface constants, OLPC detection, fbdev mode structures, and numerous VIA-local register tables and macros from headers included through `global.h`.

## Integration points
`hw.c` is the hardware integration layer used by the VIA fbdev probe and mode-setting paths. It calls into `dvi.c` for DVI mode and power, LCD files for panel programming, clock code for PLL state, mode-table helpers for timings, and acceleration/chip global state for engine generation. `via_parse_odev()` and `via_odev_to_seq()` integrate with proc/debug interfaces that accept or display output device masks.

## Risks
The file is heavily global-state driven and mode sequencing is order-sensitive; powering devices, routing sources, setting clocks, and programming CRTC registers out of order can blank or destabilize outputs. Many chip-specific constants and switch statements must be updated together for new hardware. `get_best_pll_config()` has no default initialization path for unknown chips. FIFO defaults remain zero if a chip is not matched, yet registers may still be programmed. SAMM and dual-fb paths share state across `viafbinfo`, `viafbinfo1`, `viaparinfo`, and `viaparinfo1`, making null or stale pointers risky.

## Test/build signals
Build coverage requires the full VIA fbdev object set and all register/mode macros referenced from local headers. Runtime signals include correct chip/revision logging, successful TMDS/LVDS initialization, valid IGA device masks, stable modeset across CRT, DVI, LCD, LCD2, SAMM, and dual-fb configurations, correct refresh fallback from `viafb_get_refresh()`, working output-device string parsing, correct palette initialization, and no display FIFO underrun or PLL misprogramming symptoms.
