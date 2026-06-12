# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_link.c

## Purpose
- Implements DisplayPort link training for the hibmc DP transmitter.
- Negotiates DPCD capabilities, programs lane count/rate, drives clock recovery and channel equalization, and downgrades link parameters on failure.

## Important APIs/Data Structures
- Public entry point `hibmc_dp_link_training()` runs the complete training state machine on `struct hibmc_dp_dev`.
- Helpers include `hibmc_dp_link_training_configure()`, `hibmc_dp_link_set_pattern()`, `hibmc_dp_link_training_cr_pre()`, `hibmc_dp_link_training_cr()`, `hibmc_dp_link_training_channel_eq()`, and downgrade helpers for rate/lane count.
- Uses `dp->link.cap`, `dp->link.status`, and `dp->link.train_set` to store selected link capabilities, training progress, and voltage/pre-emphasis requests.
- `HIBMC_EQ_MAX_RETRY` limits channel equalization retries.

## Control Flow
- Training starts by reading DPCD caps, clamping link rate and lane count to hardware-supported values, switching SerDes rate, then looping until success or no downgrade remains.
- Clock recovery preparation writes lane count/rate, downspread/8b10b settings, pattern 1, initial lane train sets, and SerDes TX configuration.
- Clock recovery polls DP link status up to the pre-DP-1.4 retry limit, updates TX swing/pre-emphasis from sink adjust requests, and stops when all lanes recover or retry limits are hit.
- Channel equalization switches to training pattern 2, polls link status, verifies clock recovery remains valid, updates lane training settings, and disables training pattern at the end.
- If recovery or equalization fails, the code reduces link rate or lane count and retries from the beginning.

## Dependencies
- Depends on DRM DP DPCD helpers for capability reads, training delays, link-status parsing, and DPCD writes.
- Calls the local SerDes layer through `hibmc_dp_serdes_rate_switch()` and `hibmc_dp_serdes_set_tx_cfg()`.
- Uses DP register field writes from the local register helper layer and constants from `dp_reg.h`.

## Integration Points
- Called by `hibmc_dp_mode_set()` before timing is programmed for a DP mode.
- Supplies stable `link.cap` values consumed by stream timing/TU programming and connector mode validation.
- HPD unplug handling in `hibmc_drm_dp.c` clears the status bits that decide whether this training path reruns.

## Risks
- DPCD short writes are converted to `-EIO`; any sink/AUX instability aborts or downgrades training.
- Downgrade policy is hardware-specific and can end at `-EIO` when already at minimum lane count/rate.
- Clock recovery returns success with `clock_recovered=false` to allow downgrade, so callers must inspect link status through this state machine rather than just the return code.
- Training pattern cleanup is best-effort in some error paths, making register/AUX consistency important for recovery.

## Test/Build Signals
- Build verifies the file matches DRM DP helper APIs and local SerDes prototypes.
- Runtime signals include link-training debug/error logs for DPCD writes, clock recovery retries, equalization failures, and rate/lane downgrades.
- Useful hardware tests cover HPD plug/unplug, low-bandwidth sinks, branch devices, and modes that stress HBR3 versus downgraded links.
