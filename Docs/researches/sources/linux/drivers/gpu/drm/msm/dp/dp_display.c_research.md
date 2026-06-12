# Research: sources/linux/drivers/gpu/drm/msm/dp/dp_display.c

## Purpose

`dp_display.c` is the top-level Qualcomm MSM DisplayPort/eDP platform driver. It discovers the controller instance, maps register regions, creates AUX/link/panel/control/audio submodules, binds the controller into the MSM KMS component graph, handles HPD and IRQ_HPD events, and exposes bridge-facing enable, disable, mode, PSR, debugfs, and snapshot operations used by the DRM modeset path.

## Important APIs/Data Structures

- `struct msm_dp_display_private` owns the platform IRQ, controller id, AUX/link/panel/ctrl/audio handles, public `struct msm_dp`, mapped AHB/AUX/link/P0 register windows, HPD event queue, event thread, HPD state, and audio completion.
- `struct msm_dp_desc` maps SoC-compatible register base addresses to MSM DP controller ids and wide-bus capability.
- Public entry points include `msm_dp_register()`, `msm_dp_unregister()`, `msm_dp_modeset_init()`, `msm_dp_snapshot()`, `msm_dp_display_get_modes()`, `msm_dp_display_get_test_bpp()`, `msm_dp_display_set_psr()`, and bridge callbacks declared in `dp_drm.h`.
- HPD event ids are `EV_HPD_PLUG_INT`, `EV_IRQ_HPD_INT`, `EV_HPD_UNPLUG_INT`, and `EV_USER_NOTIFICATION`.
- Runtime states include `ST_DISCONNECTED`, `ST_MAINLINK_READY`, `ST_CONNECTED`, `ST_DISCONNECT_PENDING`, and `ST_DISPLAY_OFF`.

## Control Flow

Probe validates the OF node, allocates private state, selects a `msm_dp_desc` by comparing the first memory resource against compatible-specific descriptors, detects DP versus eDP from an `aux-bus/panel` child, maps split or legacy register regions, initializes submodules, enables runtime PM, requests the IRQ, and either populates the eDP AUX bus before component registration or immediately adds the component for external DP.

Component bind stores the public DP pointer in `priv->kms->dp[id]`, registers the AUX adapter, and starts `dp_hpd_handler`. The event thread drains a small ring queue, supports delayed requeueing for replugs and wait-for-state cases, and dispatches to plug, unplug, IRQ_HPD, or user notification handlers. The hardware IRQ handler reads HPD status through the AUX block, queues HPD work, and then delegates controller interrupts to `msm_dp_ctrl_isr()`.

On plug, AUX transfers are enabled, runtime PM resumes the host, PHY is initialized, DPCD/LTTPR/sink caps are read, link requests are parsed, subconnector and PSR/audio flags are updated, sink D0 is requested, and link training is started with `msm_dp_ctrl_on_link()`. Atomic enable later sets the selected mode, optionally initializes PHY after display-off, enables the stream, configures audio and PSR, and moves to `ST_CONNECTED`. Disable pushes idle, tears down stream or link depending on sink count, waits for audio completion when needed, and updates HPD state.

## Dependencies

This file depends on DRM bridge/connector helpers, runtime PM, Linux component binding, platform IRQ and resource APIs, PHY mode APIs, AUX bus population, DP helper routines, HDMI audio notification helpers, and internal MSM modules: `dp_aux`, `dp_link`, `dp_panel`, `dp_ctrl`, `dp_audio`, and `dp_debug`.

## Integration Points

- `msm_dp_modeset_init()` is called by MSM KMS to create the DP/eDP bridge and bridge connector.
- `msm_dp_display_bind()` publishes the controller into `priv->kms->dp[]` for the rest of the display stack.
- `msm_dp_bridge_*()` callbacks are installed by `dp_drm.c` and drive the core link/stream state transitions here.
- AUX bus population connects eDP panel child devices before the DP component is added.
- Audio integration uses `drm_connector_hdmi_audio_plugged_notify()` plus `msm_dp_display_signal_audio_start()` and `_complete()`.
- Snapshot support adds register blocks only while `power_on` is true to avoid unclocked register access.

## Risks

- The HPD queue is only eight entries deep, so repeated interrupts can drop events with `-EPERM`.
- State transitions rely on `event_mutex`, delayed event requeueing, and runtime PM reference balancing; mistakes can leave the PHY on, disable clocks too early, or miss disconnect notifications.
- eDP and external DP intentionally differ in HPD ownership, bridge attachment, and PHY timing, so shared changes can regress one connector type.
- Legacy single-reg mapping has fixed fallback offsets and sizes; invalid DT resource sizing can mis-map subregions.
- Link-ready notifications are separated from stream enable, and early disconnect audio notifications are required to avoid teardown races.

## Test/Build Signals

- Build coverage requires the DP platform driver, component ops, bridge callbacks, and all internal DP submodule declarations to compile together.
- Probe logs should show correct controller instance selection and no "unknown displayport instance" or region remap errors.
- Runtime signals include successful AUX registration, HPD plug/unplug uevents, `link_ready` updates, link training completion, and clean runtime suspend/resume.
- Mode validation should reject pixel clocks above `DP_MAX_PIXEL_CLK_KHZ` after YUV420 or wide-bus adjustment and reject modes exceeding link bandwidth.
- Useful fault tests include HPD replug storms, branch devices with sink count zero, eDP PSR enter/exit through self-refresh, and disconnect while audio is enabled.
