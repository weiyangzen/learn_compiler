# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn301/dcn301_panel_cntl.c

## Purpose
This file implements DCN301 panel-control operations using direct register access. It initializes and restores PWM backlight registers, reads current brightness, reports panel power/backlight state, stores backlight register state, and constructs the generic `panel_cntl` interface.

## Important APIs/Data Structures
The public constructor is `dcn301_panel_cntl_construct`. The function table `dcn301_link_panel_cntl_funcs` supplies `destroy`, `hw_init`, `is_panel_backlight_on`, `is_panel_powered_on`, `store_backlight_level`, and `get_current_backlight`. It uses `struct dcn301_panel_cntl`, `struct panel_cntl`, and the `stored_backlight_registers` cache in the base object.

## Control Flow
`dcn301_panel_cntl_hw_init` reads the active PWM count. If the count is invalid, it restores cached PWM registers or falls back to hard-coded defaults. Otherwise, it captures current PWM state into the cache. It then enables PWM output, unlocks group registers, and returns the computed 16-bit backlight level. Brightness conversion reads period, bit count, active duty, and fractional mode, masks values to the active precision, scales duty against period using `div_u64`, and rounds.

## Dependencies
The implementation depends on `reg_helper.h`, `core_types.h`, `dc_dmub_srv.h`, `dcn301_panel_cntl.h`, and `atom.h`. Despite including DMUB headers, this DCN301 implementation uses direct MMIO-style register helpers rather than command submission.

## Integration Points
The constructor installs the function table into the common panel-control abstraction used by link and eDP code. Register tables and field masks are supplied through the header-defined structures.

## Risks
Backlight restoration assumes cached registers are valid when nonzero. Fallback constants are a last-resort BIOS workaround and may not match every panel. The brightness math shifts by `bl_int_count - 1`, so the code relies on the earlier zero-to-16 normalization.

## Test/Build Signals
Build requires the DCN301 register fields in the header to match the ASIC register definitions. Runtime signals include restored brightness after resume, valid 16-bit brightness readings, correct `PANEL_BLON`/power state reporting, and no panel regressions when BIOS leaves PWM counts at zero or one.
