# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_tunnel.c

## Purpose
This file integrates DRM DP tunnel bandwidth-allocation support with i915 DisplayPort connectors. It detects DP tunnels, enables/disables bandwidth allocation mode, allocates stream bandwidth for active and atomic modeset streams, handles suspend/resume, and participates in link bandwidth fallback.

## Important APIs and Data Structures
Public APIs include `intel_dp_tunnel_detect()`, `intel_dp_tunnel_disconnect()`, `intel_dp_tunnel_destroy()`, `intel_dp_tunnel_bw_alloc_is_enabled()`, `intel_dp_tunnel_suspend()`, `intel_dp_tunnel_resume()`, `intel_dp_tunnel_atomic_cleanup_inherited_state()`, `intel_dp_tunnel_atomic_add_state_for_crtc()`, `intel_dp_tunnel_atomic_check_state()`, `intel_dp_tunnel_atomic_compute_stream_bw()`, `intel_dp_tunnel_atomic_clear_stream_bw()`, `intel_dp_tunnel_atomic_check_link()`, `intel_dp_tunnel_atomic_alloc_bw()`, `intel_dp_tunnel_mgr_init()`, and `intel_dp_tunnel_mgr_cleanup()`.

`struct intel_dp_tunnel_inherited_state` stores per-pipe `drm_dp_tunnel_ref` entries for tunnels detected after streams were already enabled. Other key state includes `intel_dp->tunnel`, `intel_dp->tunnel_suspended`, `display->dp_tunnel_mgr`, and each CRTC state's `dp_tunnel_ref`.

## Control Flow
Detection skips eDP, updates an existing tunnel when present, and recreates it on update failure. For new tunnels, it calls DRM tunnel detection, enables bandwidth allocation if supported, allocates initial bandwidth for currently active pipes, updates tunnel state and sink caps, and returns whether userspace should be notified about bandwidth-dependent mode-list changes.

Suspend disables bandwidth allocation mode and marks the tunnel suspended. Resume optionally performs a DPRX caps read required by the TBT connection manager, re-enables bandwidth allocation, and reallocates bandwidth for the resumed stream.

Atomic checking adds tunnel group state for old/new CRTCs using a tunnel, tracks inherited tunnels whose old CRTC state lacks the current tunnel reference, computes required per-stream bandwidth from DP CRTC config, and stores it in DRM tunnel atomic state. Link checking reduces bpp via `intel_link_bw_reduce_bpp()` on tunnel `-ENOSPC`. Commit-time allocation first decreases tunnel BW where possible, then increases BW for new requirements and queues modeset retry work if allocation fails on a connected sink.

## Dependencies
The file depends on DRM DP tunnel helpers, i915 DP link-training/capability helpers, MST active-pipe discovery, atomic state, link bandwidth fallback, connector/encoder/CRTC state, and DP config bandwidth calculations.

## Integration Points
Connector detection calls tunnel detection and may trigger user notification if available bandwidth changes. MST and SST config paths call `intel_dp_tunnel_atomic_compute_stream_bw()` after computing link requirements. Atomic global checks call `intel_dp_tunnel_atomic_check_link()` alongside other link-bandwidth checks, and commit tail calls `intel_dp_tunnel_atomic_alloc_bw()`.

## Risks
The code must handle tunnels appearing after an already-active stream; inherited state exists specifically to free previously allocated bandwidth on the next modeset. Bandwidth allocation failures during increase are deferred into modeset retry work, so missing retry conditions can leave a stream underallocated. Resume has limited MST support and currently only accounts for a single provided CRTC state. Sink-cap updates must avoid overwriting cached resume state unless explicitly refreshed.

## Test and Build Signals
Build signals include `CONFIG_DRM_I915_DP_TUNNEL`/`CONFIG_DRM_XE_DP_TUNNEL` helper availability and DRM tunnel API compatibility. Runtime signals include tunnel detection/removal, BWA enable/disable, bandwidth change notifications, initial allocation for active pipes, suspend/resume recovery, `-ENOSPC` bpp fallback, and retry work when allocation fails on a connected sink.
