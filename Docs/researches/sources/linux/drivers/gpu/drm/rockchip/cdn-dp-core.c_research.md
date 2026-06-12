# Research: sources/linux/drivers/gpu/drm/rockchip/cdn-dp-core.c

## Purpose
This file implements the DRM/component-facing Rockchip Cadence DisplayPort driver. It owns device probing, firmware acquisition, EXTCON/Type-C connection tracking, bridge and encoder registration, link enable/disable sequencing, mode validation, hotplug notification, and DP audio bridge callbacks.

## Important APIs/data structures
`struct cdn_dp_device` is defined in `cdn-dp-core.h` and carries bridge, encoder, clocks, resets, firmware, ports, video/audio state, DPCD cache, and runtime state flags. `struct cdn_dp_port` models one PHY/EXTCON DP port. This file defines SoC data for RK3399, the OF match table, component ops, `cdn_dp_bridge_funcs`, and public platform driver `cdn_dp_driver`.

## Control flow
Probe allocates the device, records SoC port limits, parses port child nodes, registers PHY/extcon resources, initializes locks, and adds a component. Bind parses GRF/MMIO/clock/reset resources, creates a DRM encoder and bridge connector, registers EXTCON notifiers, and initializes the bridge. Hotplug events schedule `cdn_dp_pd_event_work()`, which requests firmware if needed, updates connection state, enables the block when connected, detects sink loss, retrains links, and emits HPD notifications. Atomic enable selects the active VOP in GRF, enables firmware/PHY/link, trains if necessary, idles video, configures video, and marks video valid.

## Dependencies
The file depends on firmware loading for `rockchip/dptx.bin`, EXTCON DP state/properties, PHY power management, clocks/resets/runtime PM, GRF regmap, DRM bridge connector infrastructure, DP helper parsing, HDMI codec bridge audio hooks, and low-level Cadence mailbox functions from `cdn-dp-reg.c`.

## Integration points
`rockchip_drm_drv.c` conditionally registers `cdn_dp_driver`. Encoder atomic check updates Rockchip CRTC state to DisplayPort output. `cdn-dp-reg.c` provides firmware, DPCD, EDID, training, video, and audio operations. Userspace sees detection and modes through the DRM bridge connector created here.

## Risks
Firmware load is mandatory and can time out after a long retry loop. Connection state spans EXTCON, DPCD sink count, PHY enablement, and cached `connected` state, so races are controlled by `dp->lock` and workqueue serialization. Mode validation depends on cached DPCD and lane count; disconnected DP rejects all modes. Multi-port fallback logic can disable one port and schedule re-enable for another. Error paths must unwind clocks, firmware state, and PHY state consistently.

## Test/build signals
Build requires `ROCKCHIP_CDN_DP`, EXTCON-compatible configuration, DP helpers, bridge connector support, and HDMI codec selection when audio is enabled. Runtime signals include firmware version logging, successful DPCD reads, EDID reads through custom block reads, stable HPD notifications, link training success, valid video after atomic enable, and working I2S/SPDIF DP audio callbacks.
