# Research: sources/linux/drivers/gpu/drm/gma500/intel_bios.c

## Purpose
This file parses Intel VBT/BDB firmware data for GMA500, extracting display feature flags, LVDS/eDP panel information, SDVO mappings, child-device records, backlight data, and fixed panel modes into `drm_psb_private`.

## Important APIs/Data Structures
The exported APIs are `psb_intel_init_bios` and `psb_intel_destroy_bios`. Important local parsers include `find_section`, `parse_edp`, `parse_backlight_data`, `parse_lfp_panel_data`, `parse_sdvo_panel_data`, `parse_general_features`, `parse_sdvo_device_mapping`, `parse_driver_features`, and `parse_device_mapping`. It consumes packed structures and block IDs from `intel_bios.h`.

## Control Flow
Initialization sets `panel_type` to invalid, prefers an opregion-provided VBT with `$VBT` signature, otherwise maps the PCI ROM and scans for the VBT signature. After locating the BDB, it parses general features, driver features, integrated LVDS panel data, SDVO panel data, SDVO mappings, child-device mappings, backlight data, and eDP parameters. Parsed modes are allocated as DRM display modes and stored in private state. Destroy frees allocated VBT-derived modes, backlight data, and related buffers.

## Dependencies
It depends on DRM DP helper constants, DRM display mode helpers, PCI ROM mapping, PSB private state, PSB Intel driver/register headers, and the packed VBT/BDB structure definitions in `intel_bios.h`.

## Integration Points
`cdv_chip_setup` calls `psb_intel_init_bios` before output init. `cdv_intel_lvds.c` uses LVDS enablement, dither, panel type, fixed mode, child devices, and backlight data. `cdv_intel_dp.c` uses child-device data to identify eDP on DP_C and uses eDP bpp/link/power sequencing defaults. `cdv_intel_display.c` uses SSC and DPLL reference flags.

## Risks
The parser trusts packed firmware data and performs limited bounds validation beyond block sizes and child-device size checks. `parse_backlight_data` uses `bl_start + 1` without an explicit NULL check after finding the LVDS options block. Many BIOS quirks are handled by permissive defaults, so malformed VBT data can alter connector presence, PLL reference selection, or fixed panel modes.

## Test/Build Signals
Build signals require VBT struct definitions and DRM mode helpers. Runtime signals include successful VBT discovery from opregion or PCI ROM, debug logs for parsed panel/eDP data, LVDS/eDP connector decisions matching firmware, fixed panel mode creation, and no memory leaks after `psb_intel_destroy_bios`.
