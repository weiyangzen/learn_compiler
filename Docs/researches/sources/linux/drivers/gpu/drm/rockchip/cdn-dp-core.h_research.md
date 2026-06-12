# Research: sources/linux/drivers/gpu/drm/rockchip/cdn-dp-core.h

## Purpose
This header defines the shared Cadence DP core data model used by the Rockchip Cadence DP bridge driver and its low-level register/mailbox implementation.

## Important APIs/data structures
Important structures are `struct audio_info`, `struct video_info`, `struct cdn_firmware_header`, `struct cdn_dp_port`, and `struct cdn_dp_device`. `cdn_dp_device` aggregates DRM bridge and Rockchip encoder objects, firmware state, MMIO/GRF resources, clocks, resets, audio/video configuration, port list, negotiated link state, and a DPCD capability cache. Enums describe audio formats and pixel encoding formats.

## Control flow
The header does not implement logic, but it defines the state shared across control paths in `cdn-dp-core.c` and `cdn-dp-reg.c`. Core lifecycle code mutates connection, firmware, active, suspended, port, and video/audio fields; register helper code consumes the same fields while talking to firmware.

## Dependencies
It includes DRM DP helpers, DRM bridge/panel/probe helpers, HDMI codec definitions, and Rockchip DRM encoder declarations. It relies on Linux types for clocks, resets, regmaps, firmware, work structures, and synchronization through included users.

## Integration points
`cdn-dp-core.c` owns allocation and lifecycle of `struct cdn_dp_device`, while `cdn-dp-reg.c` provides operations that accept the same pointer. The structures also bridge DRM state, EXTCON/PHY port state, firmware format, and DP audio/video programming.

## Risks
Because this is shared mutable state, incorrect locking around fields such as `connected`, `active`, `fw_loaded`, `active_port`, `max_lanes`, and `max_rate` can create stale mode validation or link training decisions. The firmware header uses raw little-endian fields that must be interpreted correctly by implementation code.

## Test/build signals
Compile success confirms both Cadence DP translation units agree on structure layouts and function prototypes. Runtime validation depends on coherent state transitions during hotplug, suspend/resume, firmware load, link training, video enable, and audio prepare/shutdown.
