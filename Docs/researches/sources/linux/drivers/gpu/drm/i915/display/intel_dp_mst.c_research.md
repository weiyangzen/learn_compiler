# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_mst.c

## Purpose
This file implements DisplayPort Multi-Stream Transport support for i915. It creates virtual MST stream encoders, manages dynamic MST connectors, computes per-stream bandwidth/TU/PBN/DSC configuration, coordinates atomic topology checks, and sequences enable/disable for multiple transcoders sharing one DP link.

## Important APIs and Data Structures
Public functions include `intel_dp_mst_encoder_init()`, `intel_dp_mst_encoder_cleanup()`, `intel_dp_mst_active_streams()`, `intel_dp_mst_source_support()`, `intel_dp_mst_atomic_check_link()`, `intel_dp_mst_add_topology_state_for_crtc()`, `intel_dp_mst_crtc_needs_modeset()`, `intel_dp_mst_prepare_probe()`, `intel_dp_mst_verify_dpcd_state()`, `intel_dp_mst_is_master_trans()`, `intel_dp_mst_is_slave_trans()`, and `intel_dp_mtp_tu_compute_config()`.

Key structures are `struct intel_dp_mst_encoder`, `intel_dp->mst.mgr`, `intel_dp->mst.stream_encoders[]`, dynamic `struct intel_connector` instances with `connector->mst.dp` and `connector->mst.port`, `drm_dp_mst_topology_state`, `drm_dp_mst_atomic_payload`, and `struct link_config_limits`.

## Control Flow
Initialization skips unsupported platforms/ports, installs topology callbacks, creates one virtual stream encoder per pipe, and initializes the DRM MST topology manager. The topology callback creates dynamic DisplayPort connectors, attaches every stream encoder, adds path/tile/audio/color/max-bpc properties, reads DSC/decompression capabilities, detects hblank expansion quirks, and initializes HDCP.

Atomic config computes RGB MST streams, chooses joiner pipes, tries uncompressed bandwidth first, then DSC when required by joiner limits, force flags, hblank quirks, dotclock limits, or bandwidth failure. `intel_dp_mtp_tu_compute_config()` iterates bpp values, computes local M/N and remote PBN/TU including MST/FEC/SSC overhead, aligns TU allocation, and reserves VCPI slots through DRM MST core.

Enable sequencing increments active streams, powers the sink, enables decompression, calls the primary encoder for the first stream, adds payload part1, programs transcoder clocks/MSA/PPS, sets VC payload allocation, waits ACT, adds payload part2, enables FEC/VRR/transcoder, and starts HDCP. Disable sequencing removes payloads in two phases, disables HDCP, decompression, vblank, transcoder state, infoframes, stream clocks, and finally calls primary post-disable on the last stream.

Topology atomic checks add related CRTCs/connectors when one stream needs modeset, force topology-wide modesets for some DSC decompression changes, reduce bpp on `-ENOSPC`, and track master transcoder selection on display version 12+. Probe preparation programs max link parameters into DPCD when no link is active.

## Dependencies
This file depends on DRM MST helpers, DRM atomic helpers, EDID helpers, i915 DP/link-training/DSC/FEC/audio/HDCP/VRR/PSR/DDI/scaler/pfit/tunnel/link-bandwidth code, platform workarounds, and topology-manager callbacks.

## Integration Points
The MST encoder hooks are installed into the i915 encoder pipeline and called by normal atomic modesets. Dynamic connectors integrate with DRM connector registration, mode probing, atomic best-encoder selection, HDCP, and debug properties. MST bandwidth checks interact with global link bandwidth fallback, DSC recomputation, and DP tunnel bandwidth accounting through `intel_dp_tunnel_atomic_compute_stream_bw()`.

## Risks
MST has high cross-stream coupling. A modeset or DSC change on one stream can require recomputing or modesetting every stream in the topology. TU/PBN mismatch can cause ACT failures or payload allocation bugs. Master/slave transcoder rules differ before and after display version 12. Dynamic connector lifetime depends on proper MST port references. DSC hblank quirks and decompression AUX selection are sink-specific and easy to regress.

## Test and Build Signals
Build signals include encoder hook signatures, DRM MST API compatibility, and DSC/FEC helper availability. Runtime coverage should include SST sideband sinks, multi-monitor MST hubs, DSC and non-DSC streams, UHBR and 8b/10b links, connector hotplug/removal, ACT status, HDCP on MST, topology bandwidth exhaustion with bpp fallback, and long-HPD DPCD reset detection via `intel_dp_mst_verify_dpcd_state()`.
