# Research: sources/linux/drivers/gpu/drm/drm_probe_helper.c

## Purpose

This file provides DRM output probing helpers: connector status detection, mode gathering and validation, output polling, hotplug event dispatch, fixed-mode helpers, EDID-backed connector helpers, and TV-mode fallback generation.

## Important APIs/Data Structures

The file operates on `struct drm_connector`, `struct drm_display_mode`, `struct drm_crtc`, `struct drm_encoder`, `struct drm_bridge`, and `struct drm_device::mode_config`. The module parameter `drm_kms_helper_poll` controls global polling.

Important exported APIs include `drm_helper_probe_single_connector_modes()`, `drm_helper_probe_detect()`, `drm_kms_helper_poll_init()`, `drmm_kms_helper_poll_init()`, `drm_kms_helper_poll_enable()`, `drm_kms_helper_poll_disable()`, `drm_helper_hpd_irq_event()`, `drm_connector_helper_hpd_irq_event()`, `drm_kms_helper_hotplug_event()`, `drm_kms_helper_connector_hotplug_event()`, `drm_crtc_helper_mode_valid_fixed()`, `drm_connector_helper_get_modes_fixed()`, `drm_connector_helper_get_modes()`, `drm_connector_helper_tv_get_modes()`, and `drm_connector_helper_detect_from_ddc()`.

## Control Flow

Mode probing marks existing modes stale, detects connector status unless forced, handles status changes by scheduling hotplug work, calls connector `get_modes` or fallback no-EDID mode generation, adds command-line modes, moves probed modes into the connector mode list, validates against basic limits, connector flags, YCbCr 4:2:0 rules, connector/encoder/bridge/CRTC hooks, prunes invalid modes, sorts the list, and reports count.

Polling uses `output_poll_work` to detect connectors that request connect/disconnect polling, compares epoch counters, clamps unknown poll results to the old status, and emits hotplug events on changes. HPD irq helpers perform a similar detect pass for connectors marked `DRM_CONNECTOR_POLL_HPD`.

## Dependencies

This file depends on DRM modeset locking, EDID helpers, bridge helpers, connector/crtc/encoder helper vtables, sysfs hotplug event helpers, DRM client hotplug notifications, managed cleanup, and workqueues.

## Integration Points

Drivers use these helpers as connector `fill_modes`, connector detection helpers, suspend/resume polling controls, and generic HPD handling. The helper emits uevents via `drm_sysfs_*_hotplug_event()` and notifies in-kernel DRM clients through `drm_client_dev_hotplug()`.

## Risks

Probe paths must obey modeset locking and handle `-EDEADLK` retries correctly. Polling can be disruptive for connectors whose detect operations affect active displays, so connector `polled` flags must be set carefully. Forced connector status through sysfs or command line can bypass physical detection. Mode validation relies on driver hooks returning accurate status codes.

## Test/Build Signals

Runtime signals include connector status changes, mode list contents, hotplug uevents, debug logs under the KMS category, and correct behavior of `video=` command-line modes. Tests should cover forced connectors, no-EDID fallback, EDID override fallback, HPD-only connectors, polling-only connectors, suspend/resume polling, and bridge/encoder/CRTC mode rejection.
