# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_dp_types.h

## Purpose
This header is the DisplayPort capability and protocol data contract for AMD DC. It models DP link settings, lane training state, DPCD register layouts, eDP/PSR/Replay/ALPM capabilities, DSC decoder capability blocks, LTTPR data, USB4 DP tunneling metadata, dongle capability discovery, and link-training trace state.

## Important APIs/Data Structures
- Link configuration uses `enum dc_lane_count`, `enum dc_link_rate`, `enum dc_link_spread`, `enum dp_link_encoding`, `struct dc_link_settings`, and `struct dc_lane_settings`.
- DPCD byte overlays are represented as packed-style unions such as `dpcd_rev`, `max_lane_count`, `lane_status`, `device_service_irq`, `link_service_irq_vector_esi0`, `dpcd_training_pattern`, and `dpcd_training_lane`.
- Capability aggregates include `dpcd_dsc_capabilities`, `psr_caps`, `adaptive_sync_caps`, `dc_lttpr_caps`, `dc_dongle_caps`, and the large `dpcd_caps` summary structure.
- Debug and telemetry are carried by `link_training_result`, `dp_trace_lt`, and `dp_trace`.

## Control Flow
There is no executable flow in this header. Runtime DP discovery code reads DPCD bytes over AUX, copies them into these unions and structs, then later link validation, training, DSC, PSR, Replay, and MST code consume the normalized capability fields.

## Dependencies
The file depends on `dc_types.h`, `dc_hw_types.h`, and Linux/DRM DP constants included elsewhere by users. It is a shared contract consumed by link management, stream validation, AUX helpers, DSC policy code, and debug tracing.

## Integration Points
This is one of the central integration surfaces between raw DP DPCD register space and higher-level DC policy. Values here influence link bandwidth selection, LTTPR handling, DP 1.4/2.0 encoding choices, MST payload planning, USB4 tunneling bandwidth allocation, dongle limits, and panel self-refresh or replay enablement.

## Risks
Bitfield definitions must match the DP/eDP specifications and AMD firmware expectations exactly. A width, polarity, or address mismatch can silently misclassify sink capabilities and lead to failed link training, invalid DSC selection, PSR/Replay instability, or incorrect tunneling bandwidth. The broad `dpcd_caps` aggregate is especially sensitive to partial initialization.

## Test/Build Signals
Build signals come from successful AMDGPU DC compilation across DP, eDP, MST, and DSC users. Runtime signals include AUX/DPCD dumps, link-training trace results, hotplug behavior, MST payload allocation success, DSC enablement, and PSR/Replay state transitions on DP/eDP panels.
