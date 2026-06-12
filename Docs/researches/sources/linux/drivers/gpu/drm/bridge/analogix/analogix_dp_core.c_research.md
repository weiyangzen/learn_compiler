# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c

## Purpose
This file implements the reusable Analogix DisplayPort/eDP DRM bridge core. It handles bridge and connector lifecycles, AUX registration, HPD, runtime PM coordination, panel sequencing, DP link training, video setup, fast training, PSR entry/exit, and exported platform-driver entry points.

## Important APIs/Data Structures
- `struct analogix_dp_device` from the companion header is the central state object.
- Exported APIs include `analogix_dp_probe()`, `analogix_dp_suspend()`, `analogix_dp_resume()`, `analogix_dp_bind()`, `analogix_dp_unbind()`, CRC helpers, AUX-to-platform-data lookup, and AUX getter.
- `analogix_dp_bridge_funcs` implements atomic bridge enable/disable/pre/post hooks and attach.
- `analogix_dp_connector_funcs` and helper funcs provide mode discovery, best encoder, detect, and atomic self-refresh checks when a connector is not skipped.
- Link training is tracked through `struct link_train` and `enum link_training_state`.

## Control Flow
Platform drivers call `analogix_dp_probe()` with platform data. Probe allocates bridge state, parses per-SoC limits, acquires PHY/clock/MMIO/HPD GPIO or IRQ, installs a threaded IRQ, initializes AUX callbacks, and enables runtime PM.

`analogix_dp_bind()` registers the AUX adapter and attaches the bridge to the platform encoder. Atomic enable derives video parameters from the adjusted mode, exits PSR if necessary, and otherwise calls `analogix_dp_set_bridge()`. That path runtime-resumes hardware, powers analog blocks, waits for HPD, commits the link, enables IRQs, and marks DPMS on. Commit disables the panel while training, runs fast or full link training, enables scrambling, initializes video, configures slave video mode, enables the panel, detects fast-training capability, and enables PSR when supported.

Full link training reads sink DPCD maximum rate/lane count, clamps them to platform limits, powers analog blocks, starts pattern 1, loops through clock recovery and equalizer states, writes sink training-lane adjustments, and disables training patterns on success. Fast training reuses cached lane/rate settings and emits patterns without AUX handshaking.

Atomic disable skips full shutdown for self-refresh transitions, otherwise disables panel, IRQ, analog power, runtime PM, and panel preparation. Atomic post-disable enters PSR for self-refresh by sending a VSC SDP and powering analog blocks down.

## Dependencies
- Linux platform, component, clock, PHY, GPIO, IRQ, runtime PM, OF, and IO APIs.
- DRM bridge, connector, panel, EDID, atomic, DP helper, and self-refresh/PSR concepts.
- Local MMIO primitives and constants from `analogix_dp_reg.c`/`.h`.
- Platform data and SoC type helpers from public `drm/bridge/analogix_dp.h`.

## Integration Points
- Used by SoC-specific Analogix DP platform drivers that provide encoder, panel, power hooks, attach hooks, and device type.
- Exposes a `drm_dp_aux` for panel/AUX consumers and EDID/DPCD helpers.
- Integrates with DRM panel prepare/enable/disable/unprepare sequencing.
- Hotplug IRQs call `drm_helper_hpd_irq_event()` on the bound DRM device.
- CRC exports forward to DRM DP AUX CRC helpers.

## Risks
- Bridge attach rejects `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, so callers must account for the core-created connector unless platform data skips it.
- Runtime PM calls around AUX and bridge enable must balance correctly; failures during bridge setup can leave clocks or power enabled if not unwound by callers.
- Link training relies on sink DPCD behavior and platform limits; bad DPCD values are clamped but still may produce training failures.
- PSR transitions interact with atomic self-refresh state and must not perform full panel sequencing on self-refresh entry/exit.
- Fast training is based on cached state and optional verification is disabled by a static false flag.

## Test/Build Signals
- Build validation requires both core and register objects plus platform users of exported symbols.
- Probe/bind success is shown by AUX registration and bridge attach.
- Runtime validation includes HPD detection, DPCD reads, link-training completion, panel enable, video stream valid polling, PSR status transitions, and hotplug IRQ delivery.
- Failure logs are specific for HPD timeout, link training, scrambling, video config, AUX registration, IRQ request, clock/PHY, and PSR operations.
