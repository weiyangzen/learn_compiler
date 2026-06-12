# Research: sources/linux/drivers/gpu/drm/amd/display/include/link_service_types.h

## Purpose
Defines shared DisplayPort/eDP link-service data: power states, training settings, test patterns, DPCD lane programming, LTTPR mode, and MST stream allocation copies.

## Important APIs/data structures
Important types include `dp_power_state`, `edp_revision`, `lttpr_mode`, `link_training_settings`, `dp_test_pattern`, `dp_test_pattern_color_space`, `dp_panel_mode`, `dpcd_source_sequence`, `union dpcd_training_lane_set`, and MST allocation records. Constants define DP reference frequency, byte encoding efficiency, and FEC/128b132b efficiencies.

## Control flow
No functions are defined. Link training code mutates the training-state members inside `link_training_settings` while using the rest as selected training policy. Macros classify DP PHY and square-wave patterns.

## Dependencies
Includes `grph_object_id.h`, `dal_types.h`, and `irq_types.h`; relies on DC DP lane, link, pattern, and controller constants.

## Integration points
Consumed by DP link training, compliance/test-pattern paths, eDP panel setup, LTTPR handling, DPCD programming, and MST payload passing from DM to DC.

## Risks
The file explicitly warns MST allocation data should be filled in DM and passed to DC, not used for atomic state calculations in DM. Training settings mix policy and mutable state, which can lead to code changing training decisions mid-flow.

## Test/build signals
Builds validate DP type availability. Runtime validation includes link training across lane counts/rates, LTTPR transparent/non-transparent modes, PHY test patterns, DPCD lane set bit packing on endian variants, and MST payload programming.
