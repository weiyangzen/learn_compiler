# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_mst.h

## Purpose
This header exposes the i915 DP MST interface to display modeset, bandwidth, connector, and probe code. It keeps the large MST encoder/topology implementation private while publishing the functions needed by other DP modules.

## Important APIs and Data Structures
The header declares MST encoder lifecycle functions, active-stream queries, master/slave transcoder checks, source-support detection, topology state helpers, link atomic checks, modeset-requirement checks, probe preparation, DPCD-state verification, and `intel_dp_mtp_tu_compute_config()`.

It forward-declares `struct drm_connector_state`, `struct intel_atomic_state`, `struct intel_crtc`, `struct intel_crtc_state`, `struct intel_digital_port`, `struct intel_dp`, and `struct intel_link_bw_limits`.

## Control Flow
Initialization code calls `intel_dp_mst_encoder_init()` for eligible digital ports and later `intel_dp_mst_encoder_cleanup()`. Atomic-check code uses the topology and link helpers to add required state and reduce bandwidth on failure. Enable/probe code calls `intel_dp_mst_prepare_probe()` and DPCD verification around topology discovery.

## Dependencies
The header includes only `<linux/types.h>` and depends on forward declarations for the rest. Implementations depend on DRM MST, i915 atomic state, DP link training, DSC, HDCP, and display encoder internals.

## Integration Points
This is the contract between `intel_dp_mst.c` and the broader DP stack. `intel_dp_tunnel.c`, link bandwidth code, connector atomic checks, and display enable paths rely on these declarations to coordinate shared DP-link resources.

## Risks
Callers must only use MST helpers when the connector/port actually has MST state; several functions assume valid `connector->mst.dp` or an initialized topology manager. Incorrect use during eDP or unsupported-port setup should be avoided by checking `intel_dp_mst_source_support()`.

## Test and Build Signals
Build signals are prototype consistency across DP modules. Runtime signals include successful MST encoder creation on supported platforms, no MST setup on eDP or unsupported ports, valid topology-state additions in atomic commits, and correct master/slave transcoder classification.
