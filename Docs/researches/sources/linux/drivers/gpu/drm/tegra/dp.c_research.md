# Research: sources/linux/drivers/gpu/drm/tegra/dp.c

## Purpose

`dp.c` provides reusable DisplayPort link management helpers for Tegra DRM. It probes sink capabilities over AUX, selects link configuration for a display mode, programs DPCD link settings, and performs full or fast DP link training through source-specific callbacks.

## Important APIs and Data Structures

- Public APIs from `dp.h`: `drm_dp_link_caps_copy()`, `drm_dp_link_add_rate()`, `drm_dp_link_remove_rate()`, `drm_dp_link_update_rates()`, `drm_dp_link_probe()`, `drm_dp_link_configure()`, `drm_dp_link_choose()`, `drm_dp_link_train_init()`, and `drm_dp_link_train()`.
- `struct drm_dp_link` holds probed DPCD revision, maximum rate/lane count, eDP revision, AUX read intervals, selected rate/lane count, eDP 1.4 supported rates, AUX pointer, operation callbacks, and training state.
- `struct drm_dp_link_caps` stores sink capability flags such as enhanced framing, TPS3, fast training, ANSI 8b/10b coding, and alternate scrambler reset.
- `struct drm_dp_link_train` and `struct drm_dp_link_train_set` store current request/adjust levels, pattern, and clock/channel status.
- Driver-specific `link->ops->configure()` and `link->ops->apply_training()` callbacks let SOR or other source code program local hardware before DPCD writes.

## Control Flow

`drm_dp_link_probe()` resets the link, reads the DPCD receiver capability block, derives maximum rate and lanes through DRM DP helpers, records capability bits, reads eDP revision when alternate scrambler reset is present, computes clock-recovery and channel-equalization AUX polling intervals, defaults selected configuration to maximum link capabilities, and optionally reads eDP 1.4 supported link rates.

`drm_dp_link_choose()` computes required video bandwidth from mode clock and bits per component, then searches lane counts and link rates in ascending order to pick the lowest combination meeting capacity with 8b/10b overhead. `drm_dp_link_configure()` calls source-specific configuration, writes `DP_LINK_BW_SET` and lane count, enables channel coding, and enables eDP alternate scrambler reset when supported.

`drm_dp_link_train()` initializes training state, attempts fast training only when the sink advertises fast training and valid prior settings exist, and otherwise falls back to full training. Full training configures the link, runs clock recovery with pattern 1, runs channel equalization with pattern 2 or 3, applies sink-requested voltage/pre-emphasis/post-cursor adjustments, downgrades link rate on repeated failure, and always disables training before returning.

## Dependencies

This file depends on `drm/display/drm_dp_helper.h` for DPCD constants and status helpers, DRM mode/display-info types, logging helpers, and the local `dp.h` contract. It requires a working `struct drm_dp_aux` transport, which Tegra supplies through `dpaux.c`.

## Integration Points

- Used by Tegra DP/SOR encoder code to manage link setup while leaving source-register programming in callbacks.
- Consumes AUX provided by `drm_dp_aux_attach()` and low-level transfer support in `dpaux.c`.
- Reads sink capabilities and writes DPCD settings that must match local SOR lane/rate/training pattern programming.
- `drm_dp_link_choose()` integrates with mode validation or atomic-check paths that must select a feasible link before encoder enable.

## Risks

- Fast training path currently calls `drm_dp_link_train_init()` before testing `drm_dp_link_train_valid()`, which clears `clock_recovered` and `channel_equalized`; this makes the fast-training branch effectively unreachable unless future code changes preserve trained state differently.
- `drm_dp_link_choose()` only considers fixed 1.62, 2.7, and 5.4 Gbps rates rather than the parsed eDP 1.4 custom rate table.
- Link downgrade only reduces link rate and never lane count, so marginal links may fail when a different lane/rate combination would work.
- DPCD read/write failures propagate directly and can abort modeset; callers need good hotplug and retry behavior.

## Test and Build Signals

Compile coverage requires DP helper APIs and `CONFIG_DRM_TEGRA` paths that include SOR/DP support. Runtime signals include DRM debug logs for selected rates/lanes and training phases, error logs for DPCD operations, clock recovery failure, channel equalization failure, and final full-training failure. Functional validation requires a DP/eDP sink exercising AUX capability probing and link training.
