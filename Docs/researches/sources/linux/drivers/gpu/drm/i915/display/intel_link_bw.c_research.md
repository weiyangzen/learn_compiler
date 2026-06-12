# Research: sources/linux/drivers/gpu/drm/i915/display/intel_link_bw.c

## Purpose
Provides shared display link bandwidth limit handling for atomic modesets, including BPP reduction fallback and a debugfs knob for forcing connector link BPP.

## Important APIs and Data Structures
Exports `intel_link_bw_init_limits()`, `intel_link_bw_reduce_bpp()`, `intel_link_bw_compute_pipe_bpp()`, `intel_link_bw_set_bpp_limit_for_pipe()`, `intel_link_bw_atomic_check()`, and `intel_link_bw_connector_debugfs_add()`. The core state is `struct intel_link_bw_limits`, with per-pipe `max_bpp_x16`, `link_dsc_pipes`, and `bpp_limit_reached_pipes`.

## Control Flow
Initialization seeds limits from duplicated state or `INT_MAX`, then applies any connector forced BPP. Atomic checking delegates to MST, DP tunnel, and FDI link checks; if they return `-EAGAIN`, the updated limits are validated and callers must recompute affected CRTC state. BPP reduction selects the pipe with the largest current link BPP, lowers its limit, and requests an early modeset for that pipe.

## Dependencies
Depends on DRM fixed-point helpers, debugfs, atomic state helpers, DP/DSC helpers, MST and DP tunnel link checks, FDI checks, and display min/max pipe BPP helpers.

## Integration Points
Atomic modeset code uses this as the common bandwidth fallback coordinator. Connectors expose `intel_force_link_bpp` in debugfs for DisplayPort/eDP/HDMI and FDI-backed legacy connector types.

## Risks
The forced-BPP parser accepts nonnegative decimal input into Q4 fixed point; bad validation could allow impossible BPP. The code intentionally does not disable DSC once enabled, so fallback behavior is monotonic. YUV420 has a TODO because actual link BPP can differ from pipe BPP, especially for MST allocation.

## Test and Build Signals
Atomic check tests should cover MST, DP tunnel, FDI, DSC and non-DSC outputs, forced BPP debugfs writes, invalid BPP values, repeated `-EAGAIN` recomputation, and pipe BPP minimum failures.
