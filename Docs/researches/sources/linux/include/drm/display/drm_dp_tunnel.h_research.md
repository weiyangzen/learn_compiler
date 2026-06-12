# Research: sources/linux/include/drm/display/drm_dp_tunnel.h

## Purpose
This header declares the DisplayPort tunneling manager and tunnel APIs used for bandwidth allocation and stream accounting over tunneled DP links, such as USB4-style tunnel groups. It also provides complete no-op/error stubs when DP tunneling support is disabled.

## Important APIs/data structures
- `struct drm_dp_tunnel_ref` stores a tunnel pointer and ref-tracker pointer for tracked references.
- Reference helpers include `drm_dp_tunnel_get()`, `drm_dp_tunnel_put()`, `drm_dp_tunnel_ref_get()`, and `drm_dp_tunnel_ref_put()`.
- Detection/lifecycle APIs include `drm_dp_tunnel_detect()`, `drm_dp_tunnel_destroy()`, `drm_dp_tunnel_mgr_create()`, and `drm_dp_tunnel_mgr_destroy()`.
- Bandwidth APIs include enable/disable bandwidth allocation, allocation status, allocate/get/update state, max DPRX rate/lane count, available bandwidth, and tunnel naming.
- IRQ/error APIs include `drm_dp_tunnel_handle_irq()` and `drm_dp_tunnel_set_io_error()`.
- Atomic APIs get old/new/current tunnel state, set per-stream bandwidth, enumerate group streams, check stream bandwidths, and compute required bandwidth.

## Control flow
When `CONFIG_DRM_DISPLAY_DP_TUNNEL` is enabled, a driver creates a tunnel manager, detects tunnels via AUX, enables bandwidth allocation, updates tunnel state, assigns per-stream bandwidth in atomic state, checks required bandwidth, and handles IRQ notifications. References can be tracked through `drm_dp_tunnel_ref`. When disabled, most functions return `-EOPNOTSUPP`, `ERR_PTR(-EOPNOTSUPP)`, `NULL`, `0`, or `-1` stubs.

## Dependencies
The header includes error, errno, and type headers. It forward declares `drm_dp_aux`, `drm_device`, `drm_atomic_state`, tunnel manager/state objects, and `ref_tracker`. It depends heavily on `CONFIG_DRM_DISPLAY_DP_TUNNEL`.

## Integration points
The API integrates DP AUX tunneling capability registers from `drm_dp.h`, DRM atomic state, USB4/DP tunnel bandwidth management, and driver IRQ handling. The manager object coordinates tunnel groups across streams.

## Risks
Callers must handle disabled-Kconfig stubs and error pointers. Reference helpers assume a valid tunnel when enabled; disabled stubs intentionally do nothing. Bandwidth allocation state can become stale after I/O errors or IRQ changes, so callers must update/check tunnel state. Atomic bandwidth calls can fail per-stream and return a failed stream mask.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_DRM_DISPLAY_DP_TUNNEL`. Runtime signals include tunnel detection over AUX, bandwidth allocation enablement, IRQ-driven state updates, correct atomic bandwidth rejection/acceptance, and clean manager destroy without leaked tracked references.
