# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_services_types.h

## Purpose
This header defines shared Display Manager service types for PowerPlay clock states, clock levels, watermark ranges, display configurations, ACPI brightness caps, DMUB wait modes, and ACPI PHY transition payloads.

## Important APIs/data structures
- Clock state and type enums: `dm_pp_clocks_state` and `dm_pp_clock_type`, plus `DC_DECODE_PP_CLOCK_TYPE`.
- Clock data containers: `dm_pp_clock_levels`, `dm_pp_clock_levels_with_latency`, `dm_pp_clock_levels_with_voltage`, and related item structs.
- Display and watermark data: `dm_pp_single_disp_config`, `dm_pp_display_configuration`, `dm_pp_wm_sets_with_clock_ranges`, and SOC15-specific watermark ranges.
- Backlight/ACPI types: `dm_bl_data_point`, `dm_acpi_atif_backlight_caps`, and `dm_acpi_display_type`.
- Request/config types: `dm_pp_power_level_change_request`, `dm_pp_clock_for_voltage_req`, `dm_pp_static_clock_info`, `dtn_min_clk_info`, `dm_dmub_wait_type`, and ACPI PHY transition parameter structs.

## Control flow
There is no executable flow. These types are passed through service calls declared in `dm_services.h` and other DM helper interfaces.

## Dependencies
The header includes `os_types.h` and `dc_types.h`, and forward-declares `struct pp_smu_funcs`. It depends on DC signal, lane-count, link-rate, and link-settings types for display and PHY transition descriptions.

## Integration points
The types form the data contract between Display Core algorithms and platform services for clocks, watermarks, display requirements, backlight capabilities, DMUB command wait behavior, and ACPI-managed PHY transitions.

## Risks
Several arrays have fixed maximum sizes such as `DM_PP_MAX_CLOCK_LEVELS`, `MAX_WM_SETS`, `MAX_DISPLAY_CONFIGS`, and `BL_DATA_POINTS`. Producers must set counts correctly to avoid ignored entries or out-of-bounds consumers. Clock units vary between kHz, MHz, microseconds, and percentages, so field names and comments matter.

## Test/build signals
Build signals include ABI-compatible use by service declarations and implementations. Runtime signals include correct clock-level enumeration, watermark programming, display requirement application for up to `MAX_DISPLAY_CONFIGS`, ACPI brightness parsing within the documented size bound, and PHY transition command payload correctness.
