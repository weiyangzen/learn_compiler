# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/panel_cntl.h

## Purpose
Defines embedded panel control state for backlight and panel power sequencing.

## Important APIs/Data Structures
`MAX_BACKLIGHT_LEVEL` defines the 16-bit maximum backlight level. `panel_cntl_backlight_registers` stores PWM and power-sequencer register snapshots needed during backlight init/restore. `panel_cntl_funcs` exposes destroy, hardware init, panel backlight/power state queries, backlight-level storage, driver backlight programming, and current backlight retrieval. `panel_cntl_init_data` carries context, instance, and engine ID. `panel_cntl` stores callback table, context, instance, power-sequence instance, and saved register state.

## Control Flow
Panel support constructs a `panel_cntl`, initializes hardware, stores existing PWM state, then uses driver backlight calls and power/backlight queries during eDP panel power sequencing.

## Dependencies
Includes `dc_types.h` and relies on `dc_context` from DC core types.

## Integration Points
Used by link/eDP panel control functions exposed through `link_service.h`, especially backlight and panel power operations.

## Risks
Backlight values use fixed scaling (`backlight_pwm_u16_16`) and saved registers must match the panel instance; stale restore data can leave the panel dark or at wrong brightness.

## Test/Build Signals
Runtime signals include eDP panel power-on, PWM backlight changes, suspend/resume restore, and get-current-backlight consistency.
