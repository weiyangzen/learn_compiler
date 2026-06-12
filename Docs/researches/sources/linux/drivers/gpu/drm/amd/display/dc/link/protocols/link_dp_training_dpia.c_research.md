# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.c

## Purpose
Implements DisplayPort link training for USB4 DPIA display endpoints. It combines normal DPCD training operations with USB4/DMUB `SET_CONFIG` messages needed by DPIA/DPOA tunneling, and supports transparent and non-transparent LTTPR modes.

## Important APIs/Data Structures
- `dpia_perform_link_training()` is the main entry point.
- `dpia_training_abort()`, `dpia_get_eq_aux_rd_interval()`, and `dpia_set_tps_notification()` are exported support functions.
- Internal enums `dpia_set_config_type` and `dpia_set_config_ts` encode DMUB `SET_CONFIG` message types and training stages.
- `union dpia_set_config_data` packs set-link and VS/PE payload bits.
- Phase helpers split CR/EQ into transparent and non-transparent implementations.

## Control Flow
The top-level function chooses LTTPR mode, configures channel coding, LTTPR mode, DPCD link settings, and FEC readiness, then trains hops from the DPTX-to-DPIA side toward DPRX. Non-transparent mode sends `SET_CONFIG(SET_LINK)`, `SET_CONFIG(SET_TRAINING)`, and `SET_CONFIG(SET_VSPE)` around DPCD updates; the first DPTX-to-DPIA hop is treated as successful if DPOA acknowledges. Transparent mode writes DPCD training patterns and lets DPIA/DPOA handle USB4 tunneling details. Each hop runs CR, EQ, and end-training cleanup. On success the function may re-check link-loss status; on abort it clears DPCD and link settings where possible.

## Dependencies
- Includes core DC, DPCD, DM helpers, DMUB command, `link_dpcd.h`, `link_dp_phy.h`, `link_dp_training_8b_10b.h`, `link_dp_capability.h`, and `dc_dmub_srv.h`.
- Uses `dm_helpers_dmub_set_config_sync()` and `dc_process_dmub_dpia_set_tps_notification()` for DMUB/DPIA communication.
- Reuses generic DP helpers for lane status, lane setting decisions, training pattern conversion, FEC, LTTPR parsing, and link-loss checks.

## Integration Points
- Selected for USB4 DPIA links instead of native DP training.
- Shares retry constants and lane-setting semantics with 8b/10b training.
- DPCD writes must remain consistent with DMUB `SET_CONFIG` notifications so DPOA and DPRX see matching training state.
- Uses `link->is_hpd_pending` to abort gracefully on unplug.

## Risks
- The path is highly ordering-sensitive: a lost or delayed `SET_CONFIG` ACK can require abort cleanup.
- Transparent and non-transparent LTTPR modes have different ownership of training state; choosing the wrong mode can leave DPOA and DPCD state inconsistent.
- `dpia_get_eq_aux_rd_interval()` can return a 60-second debug interval, which is useful for manual testing but dangerous if enabled unintentionally.
- Special handling for clock-sync packets and interlane alignment is specific to USB4 timing constraints.

## Test/Build Signals
- No unit tests are included.
- Build coverage requires DMUB, DPCD, and DP training symbols to match.
- Runtime signals include DMUB `SET_CONFIG` ACK status, link-training result codes, HPD-pending abort behavior, link-loss recheck, and DC hardware link-training logs.
