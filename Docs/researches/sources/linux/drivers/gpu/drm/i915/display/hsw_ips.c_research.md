# Research: sources/linux/drivers/gpu/drm/i915/display/hsw_ips.c

## Purpose
This file manages Haswell/Broadwell Intermediate Pixel Storage (IPS) for the i915 display pipeline. It decides whether IPS may be enabled for a CRTC state, sequences IPS disable/enable around atomic updates, handles hardware readout, applies platform-specific PCODE/MMIO control, and exposes debugfs controls.

## Important APIs and Data Structures
- `hsw_ips_compute_config()` decides whether `crtc_state->ips_enabled` should be true.
- `hsw_ips_pre_update()` and `hsw_ips_post_update()` disable and re-enable IPS around modesets, color updates, and fastsets.
- `hsw_ips_disable()` directly disables IPS and returns whether a vblank wait is needed before plane disable.
- `hsw_ips_get_config()` reads or infers the initial IPS state.
- `hsw_ips_min_cdclk()` exposes extra Broadwell CDCLK requirements.
- Debugfs files expose false color and status through `hsw_ips_crtc_debugfs_add()`.

## Control Flow
- `hsw_crtc_supports_ips()` restricts IPS to platforms with IPS and pipe A.
- `hsw_crtc_state_ips_capable()` additionally rejects states with more than 24 bpp.
- `hsw_ips_compute_config()` clears IPS by default, then enables it only if the state is capable, CDCLK can satisfy IPS limits, the module parameter allows IPS, CRC is off, and at least one non-cursor plane is active.
- `hsw_ips_pre_update()` calls `hsw_ips_disable()` when a modeset, split-gamma color update workaround, or transition away from IPS requires it.
- `hsw_ips_post_update()` calls `hsw_ips_enable()` when IPS should become active after the update.
- Haswell controls IPS through `IPS_CTL`; Broadwell uses `intel_parent_pcode_write(DISPLAY_IPS_CONTROL, ...)` and waits on `IPS_CTL`.
- Debugfs false-color writes update `display->ips.false_color`, lock the CRTC, and re-run enable programming for an active pipe.

## Dependencies
- Includes debugfs, DRM logging, and Intel PCODE register definitions.
- Uses i915 display MMIO helpers, display RPM references, display register/color definitions, CRTC state helpers, and parent PCODE access.
- Depends on `intel_atomic_state`, `intel_crtc`, `intel_crtc_state`, and fields such as `active_planes`, `gamma_mode`, `crc_enabled`, `pixel_rate`, and `pipe_bpp`.

## Integration Points
- Atomic modeset code calls compute, pre-update, post-update, min-CDCLK, and readout helpers through the interfaces declared in `hsw_ips.h`.
- Debugfs integration attaches IPS controls to a supported CRTC debugfs directory.
- IPS state affects CRC usability and CDCLK selection, so it interacts with color, plane, and clock computation paths.

## Risks
- Broadwell readout cannot determine actual IPS state, so the code assumes enabled to force a defined first commit.
- IPS must not be enabled before a plane is active and a vblank has occurred; sequencing violations can cause state mismatch or hardware issues.
- Haswell split-gamma LUT access requires IPS disable around color programming.
- Broadwell PCODE mailbox behavior is not fully reliable, so enabling proceeds without trusting the read-back mailbox value.
- IPS changes pipe CRC behavior, so enabling it while CRC is requested would break userspace expectations.

## Test and Build Signals
- Build validation comes from i915 display compilation with `hsw_ips.h` consumers.
- Runtime signals include DRM errors on IPS enable/disable timeouts and debugfs status output.
- Hardware validation should cover Haswell and Broadwell pipe A modesets, color updates with split gamma, CRC-disabled/CRC-enabled states, and false-color debugfs toggling.
- CDCLK validation should confirm Broadwell IPS minimum clock requests and fallback when the requested minimum exceeds max CDCLK.
