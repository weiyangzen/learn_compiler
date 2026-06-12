# Research: sources/linux/drivers/gpu/drm/tegra/dp.h

## Purpose

`dp.h` defines the local DisplayPort link abstraction used by Tegra DRM. It wraps generic DRM DP AUX/DPCD concepts into a state object that source drivers can probe, configure, train, and choose link settings with.

## Important APIs and Data Structures

- `struct drm_dp_link_caps` records DP/eDP sink capabilities relevant to link setup and training.
- `struct drm_dp_link_ops` lets the hardware-specific source driver apply local training state and configure local link hardware.
- `struct drm_dp_link_train_set` stores per-lane voltage swing, pre-emphasis, and post-cursor levels.
- `struct drm_dp_link_train` stores requested and adjusted training sets, active pattern, and recovery/equalization completion flags.
- `struct drm_dp_link` stores sink maximums, selected rate/lane count, AUX read intervals, eDP revision, eDP 1.4 supported rates, callbacks, AUX channel, and training state.
- Macros such as `DP_TRAIN_VOLTAGE_SWING_LEVEL()`, `DP_TRAIN_PRE_EMPHASIS_LEVEL()`, and `DP_LANE_POST_CURSOR()` encode training values for DPCD writes.
- Function declarations expose rate list management, capability probing, link configuration, link choice, and training.

## Control Flow

The header's intended flow is: a source driver creates/populates `struct drm_dp_link`, assigns `aux` and `ops`, calls `drm_dp_link_probe()` to read sink capabilities, optionally calls `drm_dp_link_choose()` during mode selection, calls `drm_dp_link_configure()` or lets training configure the link, then calls `drm_dp_link_train()` during encoder enable. Training uses callbacks to keep source-specific register writes outside generic DP helper logic.

## Dependencies

The header includes Linux integer types and forward-declares DRM display info, display modes, DP AUX, and the DP link object. It also relies on `DP_MAX_SUPPORTED_RATES` from the DRM DP helper headers being visible to compilation units that include this header with the proper DRM includes.

## Integration Points

- Implemented by `dp.c`.
- Consumed by Tegra SOR/DP encoder code and by `dpaux.c` indirectly through the AUX transport.
- Bridges generic DRM DP helper semantics and Tegra source-specific callbacks.
- The `ops` callback boundary is the main integration point for local hardware register sequencing.

## Risks

- The header uses names in the `drm_dp_*` namespace even though it is local to this driver tree; upstream namespace collisions are possible if equivalent core DRM helpers are introduced.
- `rates[DP_MAX_SUPPORTED_RATES]` requires consistent inclusion order and constant visibility.
- Callers must initialize `link->aux` and `link->ops` correctly; `dp.c` dereferences `link->ops->apply_training()` during training.
- Per-lane arrays are fixed at four lanes, matching current DP limits but requiring updates if future standards or helpers change expectations.

## Test and Build Signals

Build signals are type checking against `dp.c` and source drivers using the API. Runtime validation is indirect: successful DPCD capability reads, link choice, source callback execution, and stable link training on DP/eDP sinks confirm the header contract is being used correctly.
