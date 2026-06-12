# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_8b_10b.h

## Purpose
Declares the public interface and retry limits for the 8b/10b DP link-training implementation.

## Important APIs/Data Structures
- `LINK_TRAINING_MAX_CR_RETRY` caps clock-recovery attempts at 100.
- `LINK_TRAINING_MAX_RETRY_COUNT` caps repeated same-setting retries at 5.
- Declares `dp_perform_8b_10b_link_training()`, the main 8b/10b entry point.
- Declares phase helpers for clock recovery and channel equalization.
- Declares `dp_decide_8b_10b_lttpr_mode()` and `decide_8b_10b_training_settings()`.

## Control Flow
This header has no executable control flow. It defines the call boundary used by the general DP training dispatcher and by specialized training implementations that reuse the 8b/10b CR/EQ phase helpers.

## Dependencies
- Includes `link_dp_training.h` for `struct dc_link`, `struct link_resource`, `struct link_training_settings`, `struct dc_link_settings`, `enum lttpr_mode`, and `enum link_training_result`.

## Integration Points
- Used by the normal 8b/10b training implementation and by the fixed VS/PE retimer implementation.
- Retry constants shape loop termination behavior in both normal and specialized training paths.

## Risks
- The retry constants are protocol policy knobs; changing them affects sink interoperability and timeout behavior globally for consumers of these helpers.
- Exposing phase helpers makes it easy for specialized code to share behavior, but callers must supply correctly initialized `link_training_settings`.

## Test/Build Signals
- Header inclusion validates API compatibility at compile time.
- No standalone tests are defined; behavioral coverage depends on DP link-training integration tests and hardware boot/display validation.
