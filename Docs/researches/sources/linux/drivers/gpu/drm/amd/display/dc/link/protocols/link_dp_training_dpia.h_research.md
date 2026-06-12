# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.h

## Purpose
Declares the DPIA link-training interface and shared DPIA timing constant.

## Important APIs/Data Structures
- `DPIA_CLK_SYNC_DELAY` defines an approximate 16 ms delay for transmitting nine USB4 DP clock sync packets.
- `dpia_perform_link_training()` trains a USB4 DPIA DP tunnel.
- `dpia_training_abort()` clears training state after aborts.
- `dpia_get_eq_aux_rd_interval()` computes EQ polling intervals for DPRX or repeater hops.
- `dpia_set_tps_notification()` notifies DMUB/DPIA of training pattern changes.

## Control Flow
The header does not execute code. It defines the DPIA training call surface used by DP link-management code and by helper paths that need DPIA-specific abort or TPS notification behavior.

## Dependencies
- Includes `link_dp_training.h` for common DP link structures and training result enums.

## Integration Points
- Couples the DPIA implementation to the generic link-training dispatcher.
- The clock-sync delay constant is consumed by EQ training where USB4 packet timing affects success detection.

## Risks
- The public abort helper requires a valid current hop; callers must preserve hop state on failure.
- The header exposes DPIA-specific behavior to generic code, so misuse on non-DPIA links would produce incorrect DMUB/DPCD side effects.

## Test/Build Signals
- Compile-time coverage validates the DPIA training API.
- Runtime validation depends on USB4 DPIA link-training logs, DMUB ACKs, and stable post-training link status.
