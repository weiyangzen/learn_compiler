# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_auxless.c

## Purpose
Implements a simplified DP training path that skips AUX/DPCD status polling and assumes training succeeds after programming hardware patterns and waiting configured intervals.

## Important APIs/Data Structures
- `dp_perform_link_training_skip_aux()` is the only exported function in this file.
- Uses `struct link_training_settings` as the local training plan.
- Consumes `link->preferred_training_settings` through `override_training_settings()`.

## Control Flow
The function decides normal DP training settings, applies preferred overrides, emits the clock-recovery training pattern, programs lane settings, waits the CR interval, emits the equalization pattern, programs lane settings again, waits the EQ interval, switches the mainlink to video mode, logs success, and returns `true`. It does not read lane status or request updated lane settings from the sink.

## Dependencies
- Includes `link_dp_training_auxless.h` and `link_dp_phy.h`.
- Relies on `dp_decide_training_settings()`, `override_training_settings()`, `dp_set_hw_training_pattern()`, `dp_set_hw_lane_settings()`, `dp_wait_for_training_aux_rd_interval()`, `dp_set_hw_test_pattern()`, and `dp_log_training_result()`.

## Integration Points
- Used by call sites that intentionally bypass AUX link-training transactions, likely for special platforms or test paths.
- Still feeds the same HWSS training-pattern and lane-setting interfaces as normal DP training.

## Risks
- Because it never reads DPCD status, it can report success even if CR/EQ failed electrically.
- It cannot adapt voltage swing/pre-emphasis based on sink requests.
- Any caller must ensure this path is only used where AUX is unavailable by design or where success can be inferred externally.

## Test/Build Signals
- No direct tests are present.
- Compile coverage verifies the helper calls and training setting structures.
- Runtime validation must come from successful link bring-up and absence of later link-loss detection.
