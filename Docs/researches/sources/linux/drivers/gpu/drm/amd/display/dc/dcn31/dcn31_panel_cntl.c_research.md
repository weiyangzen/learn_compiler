# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.c

## Purpose
This file implements DCN31 panel control by delegating panel/backlight hardware operations to DMUB firmware commands instead of direct PWM register programming.

## Important APIs/Data Structures
`dcn31_panel_cntl_construct` initializes the concrete object. `dcn31_link_panel_cntl_funcs` supplies the generic panel-control callbacks. Commands are carried in `union dmub_rb_cmd` with `DMUB_CMD__PANEL_CNTL` type and subtypes for query, hardware init, and debug PWM frequency.

## Control Flow
`dcn31_query_backlight_info` validates that `ctx->dmub_srv` exists, fills a DMUB command with the panel power sequencer instance, and waits for a reply. State query functions call this helper and return current backlight, on/off, or power state fields. `hw_init` sends cached PWM register values to DMUB, receives refreshed cache values, and optionally sends a debug PWM frequency command if `debug.pwm_freq` is inside 200 to 6250 Hz. Construction maps `pwrseq_inst` either by DIG engine for `support_edp0_on_dp1` or by panel instance otherwise.

## Dependencies
The implementation depends on `reg_helper.h`, `core_types.h`, `dc_dmub_srv.h`, `dcn31_panel_cntl.h`, and `atom.h`. The functional dependency is DMUB command execution through `dc_wake_and_execute_dmub_cmd`.

## Integration Points
The common panel-control interface calls into this file. DMUB firmware owns the low-level PWM and power-sequencer operations. Resource construction must provide `panel_cntl_init_data` with context, instance, and engine id.

## Risks
If DMUB service is unavailable, operations return false or zero. The debug PWM command reuses command data fields for xtal and frequency, so firmware contract alignment is essential. Unsupported engine ids under `support_edp0_on_dp1` log and assert.

## Test/Build Signals
Build requires DMUB panel command definitions. Runtime signals include successful backlight query replies, cache restoration after init, correct power-sequencer mapping for eDP-on-DP1 systems, and debug PWM frequency changes only inside the allowed range.
