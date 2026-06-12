# Research: sources/linux/drivers/gpu/drm/amd/include/dm_pp_interface.h

## Purpose

This header defines the display-manager to power-play interface data structures for display-driven clock, bandwidth, and power-state decisions. It describes display configurations, clock levels, clock requests, and latency/voltage tables exchanged between display and power-management code.

## Important APIs/Data Structures

- `PP_MAX_CLOCK_LEVELS` and `MAX_NUM_CLOCKS` are both `16`; `MAX_NUM_DISPLAY` is `32`.
- `enum amd_pp_display_config_type` identifies link/configuration classes such as DP rates, HDMI rates, LVDS, DVI, wireless, and VGA.
- `struct single_display_configuration` describes one display path, including controller IDs, transmitter PHY/lane maps, timing, pixel clock, refresh, and display type.
- `struct amd_pp_display_configuration` aggregates active displays and policy inputs such as P-state disables, minimum clocks, bandwidth, vblank data, line time, and DCEF/deep-sleep clocks.
- `struct amd_pp_simple_clock_info`, `struct amd_pp_clock_info`, `enum PP_DAL_POWERLEVEL`, and `enum amd_pp_clock_type` describe clock ranges and power levels.
- `struct amd_pp_clocks`, `pp_clock_levels_with_latency`, `pp_clock_levels_with_voltage`, and `pp_display_clock_request` carry clock tables and requests.

## Control Flow

The header has no functions. Display code fills these structures from current mode/timing state, then power-management code consumes them to choose memory, engine, fabric, DCEF/DCF/DPP, PHY, pixel, or display clock states.

## Dependencies

It includes `dm_services_types.h` for base types such as `bool` and fixed-width integers. The definitions assume common clock units: many fields are in KHz, some minimum/bandwidth values use 10 KHz units, and latency fields use microseconds.

## Integration Points

The interface bridges AMD display manager and PowerPlay/SMU/DPM policy. It is used when display topology changes, modes are set, vblank timing affects memory-clock switching, and display clocks are requested or queried.

## Risks

Unit mismatches are the main risk: KHz, 10 KHz, microseconds, and normalized HDMI pixel clocks appear together. Array counts must not exceed their fixed maxima. Incorrect vblank or multi-monitor synchronization flags can lead to unsafe memory-clock switching, underflow, or unnecessary power use.

## Test/Build Signals

Build signal: display and power-management translation units should agree on these struct layouts. Runtime signal: display hotplug/modeset events should update minimum clocks and bandwidth without underflow, flicker, or clock-state rejection. Debug signal: clock tables should report no more than 16 levels and display configurations no more than 32 displays.
