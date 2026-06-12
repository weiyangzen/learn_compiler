# Research: sources/linux/drivers/gpu/drm/amd/display/modules/power/power_helpers.c

## Purpose
This file provides power-related display helpers for Adaptive Backlight Management firmware tables, DMCU/DMUB ABM configuration, Panel Self Refresh configuration, Panel Replay settings, and custom backlight capability reporting.

## Important APIs/Data Structures
- ABM data includes reduction tables, `abm_config`, `struct abm_parameters`, packed IRAM table formats `iram_table_v_2` and `iram_table_v_2_2`, and custom backlight profiles.
- Public ABM APIs are `dmcu_load_iram()` and `dmub_init_abm_config()`.
- PSR/Replay APIs include `is_psr_su_specific_panel()`, `mod_power_calc_psr_configs()`, `init_replay_config()`, `mod_power_only_edp()`, `psr_su_set_dsc_slice_height()`, Replay coasting/vtotal/frame-skip helpers, `calculate_replay_link_off_frame_count()`, and `reset_replay_dsync_error_count()`.
- `fill_custom_backlight_caps()` exports a fixed custom curve through ACPI ATIF caps.

## Control Flow
ABM table generation fills packed firmware tables from input LUT/ramping parameters and version-specific constants, then loads them through DMCU or maps them into a DMUB ABM config table. PSR helpers derive deadlines and setup fields from stream timing and DPCD caps. Replay helpers write tables inside `link->replay_settings` and derive frame skip/link-off values from refresh or DPCD deviation data.

## Dependencies
The file includes `power_helpers.h`, DMCU/ABM hardware headers, `dc.h`, `core_types.h`, and `dmub_cmd.h`. It relies on endian helpers, `ASSERT`, `ARRAY_SIZE`, DPCD capability fields, stream timing fields, and ABM/DMCU/DMUB function tables.

## Integration Points
ABM firmware loading integrates with DMCU and DMUB resource pools. PSR and Replay helpers integrate with `struct dc_link` settings and DPCD caps before firmware programming. Backlight caps integrate with ACPI/ATIF reporting.

## Risks
Firmware table layouts are packed 256-byte ABI structures, so offsets, endian conversion, and reserve areas are high-risk. `params.set` indexes ABM settings without local bounds checks. Timing calculations can divide by pixel clock or rely on nonzero vtotal/htotal. Several Replay setters assume valid link and enum indices.

## Test/Build Signals
Build should validate packed struct fields against hardware headers. Runtime signals include successful DMCU `load_iram()` for ABM versions 0x22, 0x23, 0x24 and legacy, successful DMUB `init_abm_config()`, correct PSR setup deadlines, valid DSC slice height alignment, Replay frame-skip/coasting tables, and custom backlight caps size/data.
