# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c

## Purpose
`link_dp_training.c` provides common DP link-training helpers and the top-level generic training/retry flow. It maps training patterns to DPCD and hardware patterns, decides lane settings from sink adjustment requests, configures LTTPR and channel coding, writes DPCD training registers, performs post-training checks, and coordinates fallback/retry behavior across 8b/10b, 128b/132b, fixed-VS, auxless, and DPIA-specific training implementations.

## Important APIs/Data Structures
Key public APIs include `perform_link_training_with_retries`, `dp_perform_link_training`, `dp_decide_training_settings`, `dp_decide_lane_settings`, `dpcd_set_link_settings`, `dpcd_set_training_pattern`, `dpcd_set_lane_settings`, `dpcd_set_lt_pattern_and_lane_settings`, `dp_get_lane_status_and_lane_adjust`, `dpcd_configure_lttpr_mode`, `dpcd_configure_channel_coding`, `dp_set_hw_training_pattern`, `dp_set_hw_test_pattern`, and status helpers such as `dp_is_cr_done`, `dp_is_ch_eq_done`, `dp_is_symbol_locked`, and `dp_check_link_loss_status`. Central data structures are `struct link_training_settings`, `struct dc_link_settings`, `union lane_status`, `union lane_adjust`, `union lane_align_status_updated`, and `union dpcd_training_lane`.

## Control Flow
`dp_perform_link_training` decides and overrides training settings, exits any previous training mode, configures LTTPR mode, FEC readiness for 8b/10b, and channel coding, then delegates the active sequence by encoding or fixed-VS path. It exits training mode, aborts DPIA training on USB4 failures, transitions to video idle unless skipped, logs results, and increments failure debug counters. `perform_link_training_with_retries` wraps PHY enable, panel mode setup, optional auxless/DPIA-specific training, tracing, fallback setting decisions, bandwidth sufficiency checks, PHY disable, unplug abort checks, and increasing delays between attempts.

## Dependencies
The file includes generic and specialized training headers, `link_dpcd.h`, DP trace, `link_dp_phy.h`, `link_dp_capability.h`, eDP panel control, detection, validation, firmware, link encoder config, resource, and DM helpers. It depends on DPCD core access, hardware sequencing hooks, specialized training routines, fallback policy from capability code, and timing/sleep helpers.

## Integration Points
This is the shared training orchestrator used by normal stream commits and by link capability verification. It integrates with PHY power/output state, FEC, LTTPR, DPCD register programming, DP tracing, eDP ASSR/panel mode, USB4 DPIA training paths, MST branch bandwidth updates, and fallback decisions.

## Risks
The file has several protocol-sensitive sequences where ordering matters: no non-LT AUX transactions should occur once training mode starts, LTTPR mode must be configured before per-hop training, and FEC readiness is only set for 8b/10b. Fallback loops must avoid infinite cycling through link settings. DPCD request failure on USB4 DPIA can abort training. Post-LT adjustment is only valid for specific 8b/10b/TPS cases and can otherwise be skipped.

## Test/Build Signals
Build signals include successful linkage to all specialized training implementations and DPCD/tracing helpers. Runtime signals include successful training at expected link settings, fallback to lower bandwidth after failures, correct DPCD pattern/lane writes, correct link-loss detection after idle transition, DP trace counters updating, and verified MST bandwidth updates for DPIA MST paths.
