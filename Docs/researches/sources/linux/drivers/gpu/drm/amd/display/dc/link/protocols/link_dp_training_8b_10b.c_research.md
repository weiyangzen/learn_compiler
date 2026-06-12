# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.c

## Purpose
Implements DisplayPort 8b/10b link-training policy for AMD DC links. It prepares training settings, selects LTTPR mode, runs clock recovery and channel equalization, and handles both direct DPRX and non-transparent LTTPR repeater hops.

## Important APIs/Data Structures
- `decide_8b_10b_training_settings()` initializes `struct link_training_settings` from `struct dc_link_settings`.
- `dp_decide_8b_10b_lttpr_mode()` chooses `LTTPR_MODE_NON_LTTPR`, transparent, or non-transparent mode from DPCD/VBIOS/DC config.
- `perform_8b_10b_clock_recovery_sequence()` and `perform_8b_10b_channel_equalization_sequence()` implement the two training phases.
- `dp_perform_8b_10b_link_training()` orchestrates LTTPR hop training and final DPRX training.
- Uses `union training_aux_rd_interval`, `union lane_status`, `union lane_align_status_updated`, and `union lane_adjust`.

## Control Flow
Training setup copies link rate, lane count, spread, FEC readiness, chosen CR/EQ patterns, AUX read intervals, and initial lane settings. Clock recovery repeatedly programs the hardware training pattern, writes DPCD lane settings, waits the sink-specified interval, reads lane status/adjust requests, and updates voltage swing/pre-emphasis until CR succeeds or retry limits are reached. Equalization programs TPS2/3/4, waits the EQ interval, verifies CR is still good, then checks channel EQ, symbol lock, and interlane alignment. The top-level path optionally trains each LTTPR from the farthest repeater toward DPRX, resets lane drive settings between repeater hops, then trains DPRX.

## Dependencies
- Local DP helpers: `link_dp_training.h`, `link_dpcd.h`, `link_dp_phy.h`, and `link_dp_capability.h`.
- DPCD access through `core_link_read_dpcd()` and `core_link_write_dpcd()`.
- Hardware programming helpers such as `dp_set_hw_training_pattern()`, `dp_set_hw_lane_settings()`, and `dp_set_hw_test_pattern()`.

## Integration Points
- Called by the broader DP link training machinery when the selected encoding is 8b/10b.
- Shares retry constants with the header and is reused by the fixed VS/PE retimer path.
- LTTPR offset handling integrates with repeater DPCD addresses and `repeater_training_done()`.
- FEC and training pattern choices are consumed by sink/DPRX configuration and HWSS.

## Risks
- Retry bounds protect against infinite VS oscillation, but incorrect lane adjustment parsing can still produce fallback or link-loss behavior.
- LTTPR mode selection depends on VBIOS capability bits and DC config; mismatched platform policy can choose transparent mode where non-transparent training is needed.
- AUX read interval defaults for old DPCD revisions assume LTTPR behavior and can be fragile with unusual sinks.
- Early TPS2 retimer sequencing is vendor/platform-specific and ordering-sensitive.

## Test/Build Signals
- No unit tests are present in this file.
- Build coverage comes from compiling the AMD DC DP link stack.
- Runtime signals are DC link-training logs, returned `enum link_training_result`, fallback decisions, and successful video-mode transition after training.
