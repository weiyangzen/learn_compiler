# Research: sources/linux/drivers/gpu/drm/amd/display/modules/power/power_helpers.h

## Purpose
This header declares the power helper API for ABM firmware table loading, PSR configuration, Panel Replay helpers, eDP-only detection, DSC slice-height support, and custom backlight caps.

## Important APIs/Data Structures
- `enum abm_defines` defines maximum ABM levels and config sets.
- `struct dmcu_iram_parameters` carries backlight LUT, ramping override, minimum ABM backlight, and ABM config set.
- Public functions include `dmcu_load_iram()`, `dmub_init_abm_config()`, `init_replay_config()`, Replay coasting/frame-skip setters, `calculate_replay_link_off_frame_count()`, `is_psr_su_specific_panel()`, `mod_power_calc_psr_configs()`, `mod_power_only_edp()`, `psr_su_set_dsc_slice_height()`, `fill_custom_backlight_caps()`, and Replay/PSR transition helpers.

## Control Flow
The header defines no executable flow. Callers prepare `dmcu_iram_parameters` or link/stream/config objects and call implementation helpers in `power_helpers.c` before programming firmware or updating link settings.

## Dependencies
It includes DMCU, ABM, and core display type headers. It forward-declares `struct resource_pool` and uses types such as `struct dc_link`, `struct replay_config`, `struct psr_config`, `struct dc_state`, and `struct dc_stream_state`.

## Integration Points
This header is consumed by display power, PSR, Replay, ABM, and backlight code. It exposes helpers that sit between high-level link policy and hardware/firmware programming.

## Risks
The API passes raw pointers and assumes callers provide initialized DC/link/stream/resource objects. `dmcu_iram_parameters` requires a valid LUT pointer and size; invalid values can lead to assertions or invalid firmware tables in the implementation.

## Test/Build Signals
Build signals are successful compilation of power-helper callers. Runtime validation should exercise DMCU and DMUB ABM setup, PSR config calculation, Replay coasting updates, DSC slice-height validation, eDP-only checks, and custom backlight cap filling.
