# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lspcon.c

## Purpose
Handles LSPCON DP-to-HDMI bridge detection, mode control, HDR capability detection, resume recovery, and vendor-specific infoframe programming.

## Important APIs and Data Structures
Exports `intel_lspcon_init()`, `intel_lspcon_active()`, `intel_lspcon_detect_hdr_capability()`, `intel_lspcon_resume()`, `intel_lspcon_wait_pcon_mode()`, `intel_lspcon_infoframes_enabled()`, and digital-port hooks `lspcon_write_infoframe()`, `lspcon_read_infoframe()`, `lspcon_set_infoframes()`, `lspcon_infoframes_enabled()`. Key state is `struct intel_lspcon` fields such as `active`, `mode`, `vendor`, and `hdr_supported`.

## Control Flow
Initialization wakes native AUX if possible, detects a dual-mode LSPCON over DDC/AUX, waits for or switches to PCON mode, reads DPCD caps, detects vendor OUI, enables YCbCr 4:2:0, and marks active. Infoframe writes use vendor-specific DPCD offsets for MCA or Parade AVI infoframes, while gamut metadata delegates to the HSW HDMI infoframe path. Resume reinitializes inactive bridges, waits for expected mode, applies a PCON recovery workaround, and switches back to PCON if needed.

## Dependencies
Depends on DRM DP dual-mode and LSPCON helpers, DP AUX/DPCD access, HDMI infoframe helpers, DRM EDID/connector state, `intel_dp`, `intel_hdmi`, `intel_de`, and display register definitions for HSW DIP metadata.

## Integration Points
Attached to `struct intel_digital_port` and used by HDMI-over-DP bridge paths. It influences connector capabilities (`ycbcr_420_allowed`), infoframe hooks, HDR reporting, and suspend/resume handling for VBT-marked LSPCON ports.

## Risks
Vendor-specific DPCD protocols have retries and settle timeouts; failures can silently drop AVI/HDR metadata or leave the bridge in LS mode. Parade devices require a longer PCON settle timeout. `lspcon_read_infoframe()` does not implement AVI readback, so state verification is partial.

## Test and Build Signals
Test with Parade and MegaChips LSPCON hardware, HDMI 1.4 and HDMI 2.0 sinks, YCbCr 4:2:0 modes, HDR metadata, resume from suspend, and AUX/DDC error injection. Build with DP dual-mode and HDMI infoframe helpers.
