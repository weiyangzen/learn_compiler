# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdmi.c

## Purpose

`intel_hdmi.c` implements i915 HDMI connector support. It covers HDMI infoframe programming across display generations, HDMI mode validation and pipe configuration, EDID/DDC and DP dual-mode adapter handling, SCDC scrambling, CEC notifier registration, HDMI HDCP shim operations, connector functions, DDC pin selection, and HDMI DSC helper calculations.

## Important APIs and Data Structures

- `intel_hdmi_init_connector()` creates and wires a DRM HDMI connector, DDC adapter, helper functions, properties, encoder attachment, HDCP initialization, and CEC notifier.
- `intel_hdmi_compute_config()` builds HDMI pipe state: sink type, audio, bpc, TMDS clock, output format, limited range, scrambling, VRR, and infoframes.
- `intel_hdmi_mode_valid()` validates modes against transcoder limits, dotclock, HDMI FRL absence, YCbCr 4:2:0 support, panel fitting, TMDS clock limits, and plane size.
- Infoframe API: `intel_infoframe_init()`, `intel_hdmi_infoframe_enable()`, `intel_hdmi_infoframes_enabled()`, `intel_read_infoframe()`, `intel_hdmi_fastset_infoframes()`, `hsw_write_infoframe()`, and `hsw_read_infoframe()`.
- HDMI HDCP shim callbacks implement `struct intel_hdcp_shim` for HDMI receiver DDC registers, HDCP 2.2 message registers, signalling, capability, and link checks.
- Connector function tables `intel_hdmi_connector_funcs` and `intel_hdmi_connector_helper_funcs` bind detection, forcing, modes, atomic property handling, registration, and atomic checks.
- DSC helpers `intel_hdmi_dsc_get_slice_height()`, `intel_hdmi_dsc_get_num_slices()`, and `intel_hdmi_dsc_get_bpp()` compute HDMI 2.1 DSC transport parameters.

## Control Flow

Connector creation starts in `intel_hdmi_init_connector()`. It rejects invalid ports or insufficient lanes, chooses a DDC pin from VBT or platform defaults, initializes a DRM connector with DDC, installs helper functions, enables HDMI properties, attaches the encoder, initializes HDCP if supported, and registers CEC notifier state.

Detection flows through `intel_hdmi_detect()`: it checks display/device access, gets GMBUS power, optionally checks digital-port hotplug state, clears old EDID, reads EDID over DDC with a bit-banging fallback, updates display info, detects DP dual-mode adapters, and updates CEC physical address. Forced detection reuses the EDID setup path when the connector is forced connected.

Mode validation starts with CPU transcoder validation and dotclock checks, handles frame-packing and double-clock modes, rejects modes above 600 MHz because the platforms here do not support FRL, chooses RGB or YCbCr 4:2:0 sink format, validates panel fitting, tries valid TMDS clocks at supported bpc values, and falls back to YCbCr 4:2:0 when allowed. `intel_hdmi_compute_config()` then computes actual pipe state, first respecting downstream TMDS limits and then relaxing them if necessary, sets audio, color range, lane count, SCDC scrambling/high TMDS ratio, VRR, GCP, AVI, SPD, vendor, and HDR DRM infoframes.

Infoframe setup is generation-specific. `intel_infoframe_init()` assigns function pointers for VLV/CHV, G4x, DDI/HSW, LSPCON, IBX, or CPT paths. Set functions disable or clear DIP enable bits, write GCP where supported, then pack and write enabled AVI, SPD, vendor, and DRM infoframes. Read functions reverse the hardware-specific DIP byte layout.

HDCP integration is via `intel_hdmi_hdcp_shim`. HDCP 1.4 reads and writes DDC offsets for An, BKSV, BSTATUS, BCAPS, Ri, KSV FIFO, and V prime, uses `intel_gmbus_output_aksv()` for Aksv, toggles DDI HDCP signalling, and validates Ri on link checks. HDCP 2.2 waits for RXSTATUS message availability, writes to HDMI HDCP 2.2 write-message registers, reads from read-message registers, checks reauth/topology bits, and detects HDCP 2.2 support through the version register.

## Dependencies

This file depends on DRM HDMI, EDID, HDCP, SCDC, atomic helper, and CEC interfaces. It uses i915 display modules for DDI, registers, GMBUS, audio, BIOS/VBT data, LSPCON, panel fitting, VRR, DPLL matching, PHY/DDC mapping, and HDCP. It includes `intel_hdcp_regs.h` and `intel_hdcp_shim.h` to implement HDMI HDCP.

## Integration Points

- DRM connector core receives callbacks for detect, force, mode validation, property get/set, registration, unregister, and destroy.
- Encoder and pipe computation integrate through `struct intel_encoder`, `struct intel_crtc_state`, and `struct drm_connector_state`.
- DDC/GMBUS is used for EDID, DP dual-mode adapter registers, and HDMI HDCP receiver registers.
- SCDC is used for HDMI 2.0 scrambling and high TMDS clock ratio.
- HDCP core integrates through `intel_hdcp_init()` and the HDMI shim.
- CEC uses `cec_notifier_conn_register()` and source physical address updates from EDID.

## Risks

The file has many platform-specific branches. DDC pin selection can conflict with another encoder or with bad VBT data. Infoframe register programming differs across generations and can regress audio/video metadata if DIP enable bits or byte packing are wrong. Mode validation must balance spec limits, source limits, sink limits, and user-forced modes. HDMI 2.1 FRL is explicitly unsupported, so high-clock mode pruning is intentional. HDCP DDC transactions must match HDMI register offsets and message timeouts. Scrambling must be configured before enabling the port because sinks may disable it if the scrambled clock does not arrive quickly.

## Test and Build Signals

Build signals include all HDMI, HDCP, SCDC, CEC, and platform helper symbols resolving. Runtime signals include successful HDMI detection and EDID parsing, correct mode pruning, stable 4:2:0 fallback, expected bpc/TMDS selection in DRM debug logs, correct AVI/SPD/vendor/HDR infoframe state, audio availability matching EDID or forced property, successful SCDC scrambling for high TMDS clocks, CEC physical address updates, HDCP 1.4/2.2 authentication over HDMI, and DSC helper outputs matching HDMI sink/source constraints.
