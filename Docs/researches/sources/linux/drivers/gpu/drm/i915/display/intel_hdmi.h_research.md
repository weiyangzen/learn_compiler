# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hdmi.h

## Purpose

`intel_hdmi.h` declares the public HDMI helper interface used by i915 display encoder, connector, modeset, infoframe, and DSC code. It exposes HDMI connector initialization, pipe configuration, sink scrambling, infoframe programming, color-range and bpc helpers, TMDS clock calculation, and HDMI DSC parameter helpers.

## Important APIs and Data Structures

- Connector and config APIs: `intel_hdmi_init_connector()`, `intel_hdmi_compute_has_hdmi_sink()`, `intel_hdmi_compute_config()`, and `intel_hdmi_encoder_shutdown()`.
- Sink control APIs: `intel_hdmi_handle_sink_scrambling()` and `intel_dp_dual_mode_set_tmds_output()`.
- Infoframe APIs: `intel_infoframe_init()`, `intel_hdmi_infoframes_enabled()`, `intel_hdmi_infoframe_enable()`, `intel_hdmi_read_gcp_infoframe()`, `intel_hdmi_fastset_infoframes()`, `intel_read_infoframe()`, `hsw_write_infoframe()`, and `hsw_read_infoframe()`.
- Format/clock APIs: `intel_hdmi_limited_color_range()`, `intel_hdmi_bpc_possible()`, `intel_hdmi_tmds_clock()`, and `intel_hdmi_is_frl()`.
- DSC APIs: `intel_hdmi_dsc_get_bpp()`, `intel_hdmi_dsc_get_num_slices()`, and `intel_hdmi_dsc_get_slice_height()`.
- Forward declarations keep the header independent from full DRM/i915 type definitions.

## Control Flow

Encoder setup calls `intel_infoframe_init()` to install generation-specific infoframe function pointers and `intel_hdmi_init_connector()` to create the connector. During atomic mode computation, display code calls `intel_hdmi_compute_has_hdmi_sink()` and `intel_hdmi_compute_config()` to fill HDMI-specific pipe state. During enable or fastset, callers use infoframe helpers and SCDC scrambling control. Shutdown paths can call `intel_hdmi_encoder_shutdown()` to restore DP dual-mode TMDS output behavior.

## Dependencies

The header includes only `<linux/types.h>` and uses forward declarations for DRM and i915 types, plus `enum hdmi_infoframe_type`, `enum intel_output_format`, and `union hdmi_infoframe`. Implementation dependencies are contained in `intel_hdmi.c`.

## Integration Points

This header is the contract between HDMI implementation and the rest of the i915 display driver. It is consumed by encoder enable/disable paths, pipe-state computation, state readout, audio/infoframe handling, and DP/HDMI interoperability code for dual-mode adapters and LSPCON-style paths.

## Risks

Because the header exposes helpers used from several display paths, signature or semantic changes can break modeset, fastset, state readout, or connector initialization. The infoframe helpers require callers to pass matching `intel_crtc_state` and enabled infoframe types. The TMDS and DSC helpers encode HDMI transport assumptions, so callers must pass output format and fractional-bpp capabilities consistently.

## Test and Build Signals

Compile-time signals include mismatched prototypes and missing forward declarations in users of HDMI helpers. Runtime signals include successful HDMI connector creation, correct mode computation, correct infoframe read/write behavior, sink scrambling setup, DP dual-mode TMDS handling, and sane DSC slice/bpp calculations for HDMI 2.1-related paths.
